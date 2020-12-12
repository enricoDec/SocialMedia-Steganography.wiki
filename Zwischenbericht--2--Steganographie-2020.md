# Projektstudium - Verborgene Nachrichten in Social Networks mittels Steganographie 2020


### Teilnehmer:

* Enrico de Chadarevian
* Robert Dreyer
* Omar El-Issa
* Mario Fenzl
* Henk-Joas Lubig
* Richard Rudek
* Mario Teklic
* Selina Wernike

### Dozent:

* Thomas Schwotzer
# Inhalt
1. [Nutzen](#nutzen)
   1. [Implementierte Funktionen](#implementierte-funktionen)
   2. [Nicht umsetzbare Funktionen](#nicht-umsetzbare-funktionen)
2. [Datenformate](#datenformate)
   1. [PNG](#png-henk-joas-lubig)
   2. [JPEG und GIF](#jpeg-und-gif-selina-wernike)
   3. [MP3](#mp3-richard-rudek)
   4. [Video](#video-enrico-gamil-toros-de-chadarevian)
3. [Social Media API's](#social-media-api-s) 
   1. [Reddit API & Imgur API](#imgur-mario-teklic)
   2. [Instagramm API & Tumblr API](#instagram-mario-fenzl)
   3. [Twitter API](#twitter-api-omar-el-issa)
   5. [Persistenz für API Keywords und Zeitpunkt der letzten Suchanfrage](#persistenz-für-api-Keywords-und-Zeitpunkt-der-letzten-Suchanfrage-robert-dreyer)
4. [Android Archive](#android-archive-mario-teklic)
   1. [Aufbau](#aufbau)
   2. [Umgesetzt](#umgesetzt)
   3. [Einbau in anderes Android Projekt](#einbau-in-anderes-android-projekt)
***
# Nutzen
## Allgemein
Die Bibliothek bietet, als zentrale Elemente, zwei Interfaces und eine abstrakte Klasse (SocialMediaSteganographie, Steganographie und SocialMedia)  an. Die Schnitstelle zum Nutzer, welche alle anderen Klassen zusammenführt ist SocialMediaSteganographie. Für das Enkodieren und Dekodieren der einzelnen Datenformate ist Steganographie zuständig. Das Hochladen bzw. Herunterladen von Daten auf eine Social Media Plattform übernimmt die Klasse SocialMedia. Bisher lassen sich durch Kombination der beiden Letzteren steganographische Inhalte in ein soziales Netzwerk posten bzw. downlaoden. Im Folgenden wird genauer auf die bereits umgesetzten, sowie nicht umsetzbaren Funktionen der Bibliothek eingegangen (Stand 12.12.2020).

### Unterstützte Formate:

#### Implementierte Funktionen
Die steganographische Bearbeitung eines Datenformats wird über das Interface Steganography umgesetzt.
Dazu gehört das **Enkodieren**, mit welchem man ein Datenformat und eine zu verschlüsselnde Paylaoad übergibt. Anschließend wird die Payload im Datenformat versteckt und die bearbeitete Datei wird zurückgegeben.
Über das **Dekodieren** können die im Datenformat versteckten Informationen wieder herausgelesen werden. Der User erhält die versteckte Payload zurück.

```java
Steganography steg = new ImageSteg() //new VideoSteg, new AnimatedGIF, new MP3Steganography
byte[] steganographicData = steg.encode(media, payload) // media: image / mp3 / video
byte[] hiddenMessage = steg.decode(steganographicData)
```

Folgende Formate lassen sich steganographisch bearbeiten:

**Bildformate:**
* PNG (24 und 32 Bit Farbtiefe)
* GIF (8 Bit Farbtiefe - Farbtabelle)
```java
// Variables
// -------------------------------------------------
byte[] message2Hide = "Hallo Welt".getBytes();
byte[] imageFileAsByteArray = ByteArrayUtils.read(new File("some/path/to/anImage.png"));
Steganography steganography = new ImageSteg();
long seed = 1234L;  // optional, can be used to influence how the message is hidden in the image

// Encode
// -------------------------------------------------
byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide);
// or byte[] steganographicImage = steganography.encode(imageFileAsByteArray, message2Hide, seed); // to use a custom seed

// Decode
// -------------------------------------------------
byte[] hiddenMessage = steganography.decode(steganographicImage);
// or byte[] hiddenMessage = steganography.decode(steganographicImage, seed); // if a custom seed was used
 ```
Animierte Formate müssen zuerst in ihre einzelnen Frames aufgespalten werden, diese können dann en- und dekodiert werden.
* Animiertes GIF
```java
//Variables
byte[] payload = "HelloWorld".toBytes() // Message to hide
byte[] animatedGif = Files.readAllBytes(file.toPath()); //Load gif from file
//Encode 
AnimatedGif gifUtil = new AnimatedGif();
byte[] hiddenAnimatedGIF = steganography.encode(animatedGif, payload);

// Decode
byte[] payload = steganographie.decode(hiddenAnimatedGif);
 ```

**Videoformate:**
* AVI(CorePNG)

**Config**
```java
//CONFIG
//Optional but suggested
ImageIO.setUseCache(false);
videoSteg.setDebug(true);
//Can be omitted (Default is Single-threaded) 
//When Encoding both DecodingThreads and EncodingThreads are used (Video is Decoded to Buffered Images)
videoSteg.setMaxDecodingThreads(MAX_NUMBER_OF_THREADS_TO_DECODE);
videoSteg.setMaxEncodingThreads(MAX_NUMBER_OF_THREADS_TO_ENCODE);
```
**Encode**  
*Carrier* (Video hier) darf alle [hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders) gelistete Formate haben  
*Payload* (Geheime nachricht)
```java
//CARRIER
File carrier = new File("PATH_TO_CARRIER");
//PAYLOAD
File payload = new File("PATH_TO_PAYLOAD");

VideoSteg videoSteg = new VideoSteg();

//ENCODE
byte[] stegVideo;
//Option 1: With Default Seed
stegVideo = videoSteg.encode(Files.readAllBytes(carrier.toPath()), Files.readAllBytes(payload.toPath()));
//Option 2: With Custom Seed
stegVideo = videoSteg.encode(Files.readAllBytes(carrier.toPath()), Files.readAllBytes(payload.toPath()), CUSTOM_SEED_L);

//Save Result to File
FileOutputStream fileOutputStream = new FileOutputStream(new File("PATH_TO_SAVE_LOCATION/Steg-Video.avi"));
fileOutputStream.write(stegVideo);
fileOutputStream.close();
```
**Decode**
```java
File stegVideo = new File("PATH_TO_SAVE_LOCATION/Steg-Video.avi");

//DECODE
byte[] secret;
VideoSteg videoSteg = new VideoSteg();
//Option 1: If Default Seed used to Encode
secret = videoSteg.decode(Files.readAllBytes(stegVideo.toPath()));
//Option 2: If Custom Seed used to Encode
secret = videoSteg.decode(ByteArrayUtils.read(stegVideo), CUSTOM_SEED_L);

//Save Output
FileOutputStream secretOutput = new FileOutputStream(new File("SAVE_LOCATION/PAYLOAD.FORMAT"));
secretOutput.write(secret);
secretOutput.close();
```

**Audioformate:**
* MP3
```java
// Variables
// -------------------------------------------------
byte[] message = "Hallo Welt".getBytes();
byte[] mp3Bytes = ByteArrayUtils.read(new File("path/to/mp3File.mp3"));
long seed = 1234L;  // optional, can be used to influence how the message is hidden in the byte array
Steganography steganography = new MP3Steganography();  // uses default Overlay
                           // new MP3Steganography(MP3Overlays.MP3ShuffleOverlay)  // uses shuffle Overlay

// Encode
// -------------------------------------------------
byte[] encodedBytes = steganography.encode(mp3Bytes, message /* , seed */ );

// Decode
// -------------------------------------------------
byte[] decodedMessage = steganography.decode(encodedBytes /* , seed */ );
 ```

### Unterstützte API's
Die abstrakte Klasse SocialMedia definiert verschiedene Funktionen für die verschiedenen PlattformImplementationen. Der Nutzer wird zuerst bei der entsprechenden Plattform angemeldet.
Danach lassen sich die steganographischen Dateien hochladen. Zusätzlich werden die Datenformate unter einem bestimmten Keyword gepostet. Das Herunterladen von Inhalten kann sowohl manuell, als auch über einen Subscription erfolgen. Dabei wird nach einem bestimmten Keyword gesucht.
Die gefunden Dateien können dann an das Steganographie Interface geschickt werden.

#### Reddit
Die Unterstützten Operationen:
* Anmelden
* Hochladen
* Downloaden
* Suchen
* Automatisch im Intervall Suchen

Die unterstützten Datenformate:
* PNG

Mit Reddit ist es möglich Steganograhische Daten **hochzuladen** und auch wieder **herunterzuladen**. 
Bisher funktionierte der Upload eines PNGs der mit dem Henk-Algorithmus steganographisch bearbeitet wurde. 
Nach dem Herunterladen konnten die Daten über den Algorithmus entnommen werden.

```java
//Setup
SocialMedia socialMedia = new Imgur();
socialMedia.setToken(new Token("e1e5f0ff327cb45aa5440f456297317cbcb77859", 100));
SocialMediaSteganography sms = new SocialMediaSteganographyImpl(new ImageSteg());

//Carrier, Payload
byte[] byts = BlobConverterImpl.downloadToByte("https://compress-or-die.com/public/understanding-png/assets/lena-dirty-transparency-corrected-cv.png");
String payload = "This is a secret message which was built by ProjectStudiumSteganography";

//Encode and Post
sms.encodeAndPost(socialMedia, byts, payload.getBytes());
```

Logoutput wäre nach diesem Vorgang folgender:

```
Dez. 08, 2020 11:56:01 VORM. apis.reddit.RedditUtil isImageUploadAllowed
INFO: Response Code: 200. No error.
Dez. 08, 2020 11:56:03 VORM. apis.imgur.Imgur uploadPicture
INFO: Successfull uploaded anonymously.
URL: https://i.imgur.com/AKrioOX.png
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Response code: 200
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Uploaded: https://www.reddit.com/r/test/comments/k928l6/hello_world/
Dez. 08, 2020 3:05:39 NACHM. socialmediasteganography.SocialMediaSteganographyImpl searchForHiddenMessages
INFO: Decoded successfully.
Hidden message was: This is a secret message which was built by ProjectStudiumSteganography
```

#### Imgur
Die Unterstützten Operationen:
* Anmelden
* Hochladen
* Downloaden
* Suchen
* Automatisch im Intervall Suchen

Die unterstützten Datenformate:
* PNG, TIFF
* GIF
* AVI

Mit Imgur unterstützt die gleichen Funktionen wie Reddit. Imgur lässt jedoch mehr Datenformate zu. Auch hier wurde bereits ein erfolgreicher Test mit einem steganographisch bearbeiteten PNG durchgeführt.

Weitere Codebeispiele und Implementationsbeispiele sind unter Reddit und Imgur zu finden.

#### Twitter
Die Unterstützten Operationen:
* Anmelden
* Hochladen
* Downloaden
* Suchen
* Automatisch im Intervall Suchen

Die unterstützten Datenformate:
* PNG
* GIF

Auf Twitter müssen noch Tests mit steganographisch bearbeiteten Datenformaten durchgeführt werden. 
#### Tumblr
Die Unterstützten Operationen:
* Anmelden
* Downloaden
* Suchen
* Automatisch im Intervall Suchen

Die unterstützten Datenformate:
* PNG
* GIF

Für Tumbler muss eine noch eine Funktion zum herunterladen der Dateien implementiert werden.

***

## Nicht umsetzbare Funktionen
### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 
Alle Dienste die nur JPEG zulassen sind daher nicht mit dieser Bibliothek nutzbar.

### MP4 H.264 (Verlustbehaftete Video Formate)
Da alle Informationen aller Frames zu speichern sehr schnell zu einer riesigen Datenmenge führen würde, versuchen die meisten codecs diese irgendwie stark zu reduzieren. Das heißt auch oft, dass Video Formate eine Form von Kompression implementieren, meistens verlustbehaftet. Das verringert stark die Optionen zur Verfügung um Daten Steganographisch in einem Video zu verstecken. 

Die Idee war aber ein H264 codiertes Video direkt zu decodieren und encodieren ohne zwischenschritte um zu vermeiden, dass das Payload in irgendeiner Stelle geschrieben wird die vielleicht später wegen Kompression verändert oder überschrieben wird.
Eine mögliche Lösung dafür ist das Payload mittels Manipulation der MVs des Video zu enkodieren. Dafür braucht man ein Tool was MVs eines Video auslesen, manipulieren und schreiben kann. 

Erste Möglichkeit, man schreibt dieses Tool selbst, das würde heißen ein Transkoder selbst zu implementieren und dieses für jedes codec was man unterstützen will. Möglich, aber eine sehr, sehr große Aufgabe.
Zweite Variante ein schon existierendes Tool zu benutzten. Ich konnte aber nicht viele libraries die in Java geschrieben sind finden, die es ermöglichen Video zu decodieren und encodieren. 
Eigentlich nur eine "pure" Java library, [**Jcodec**](https://github.com/jcodec/jcodec) (sehr schlecht dokumentiert). Mögliche gründen der sehr wenige native Java librarys sind wahrscheinlich, dass Videoverarbeitung sehr platformabhängig ist und platformabhängigkeit in Java macht wenig sinn. Ein weiterer Grund ist, um Video zu en- und dekodieren muss man viel mit Arbeitsspeicher arbeiten und am besten direkt „Hardware acceleration“ benutzen, was ja in Java kaum direkt machbar ist.
Aus diese Gründen würde diese Variante verworfen.

### TikTok
Eine der ersten Ideen war die Verwendung von TikTok. TikTok ist ein soziales Netzwerk mit welchem mam kurze Videoclips hochladen und somit veröffentlichen kann. Das Netzwerk wird hauptsächlich für Musikvideos verwendet.
Bereits in einem führen Stadium wurde TikTok verworfen, da das Unternehmen keine aussreichende API anbietet mit der man die gewünschten Funktionen umsetzen kann.


### YOUTUBE-API 
Eine Verwendung von Youtube ist für dieses Projekt ist nicht möglich.
Das liegt daran das es in Java nicht möglich ist Videos im .mp4 Container steganographisch zu kodieren.
Youtube bietet zwar den Upload der Files in den unterschiedlichsten Formaten an, diese werden jedoch Intern wieder zu .mp4 konvertiert/rekodiert.
Des weiteren ist es nur von Google geprüften APIs möglich die Upload Funktion zu verwenden.


### Dailymotion
Eine Verwendung von Dailymotion ist für dieses Projekt ebenfalls ist nicht möglich.
Das liegt daran das es in Java nicht möglich ist Videos im .mp4 Container steganographisch zu kodieren.
Dailymotion bietet zwar den Upload der Files in den unterschiedlichsten Formaten an, diese werden jedoch Intern wieder zu .mp4 konvertiert/rekodiert.

### Vimeo

Vimeo ist zwar für eine sehr hohe Qualität der Videos bekannt, eine Verwendung von Vimeo ist jedoch für dieses Projekt ebenfalls ist nicht möglich.
Auch hier liegt es an der Internen Konvertierung/Rekodierung der Formate zu .mp4 und den damit verbunden Datenverlust.

***

# Datenformate

## PNG (Henk-Joas Lubig)

### 0. Vorbemerkung
Weite Teile dieses Kapitels entsprechen dem gleichnamigen Kapitel im ersten Zwischenbericht. Aktualisierte Teile sind in den Überschriften vermerkt, der Text des ersten Zwischenberichts ist zitiert / ausgegraut, wenn er Aktualisierungen erfahren hat.

Abschnitte, die die Nutzung der Bibliothek betreffen haben Unterabschnitte, die auf mögliche (zukünftige) Änderungen an der Nutzung eingehen.

### 1. Allgemein (Aktualisiert)
>Zu Beginn des Projekts lag der Fokus ausschließlich auf dem PNG-Format. Da ein Bild dieses Formats verlustlos gespeichert wird, kleine Änderungen von Farben also erhalten bleiben, ist PNG nach wie vor ein guter Kandidat für die Steganografie.
>
>Inzwischen können von unserer Implementation auch andere Bildformate unterstützt werden (Abschnitt 2.2), allerdings sollten wir uns weiterhin auf Formate mit verlustloser Speicherung / Komprimierung konzentrieren, da die Bearbeitung von Formaten mit verlustbehafteter Speicherung wahrscheinlich zu aufwändig ist, insbesondere im Hinblick auf die begrenzte Zeit dieses Projekts.

Seit dem ersten Zwischenbericht wurde die meiste Arbeitszeit auf die Benutzbarkeit, Lesbarkeit, und Struktur der bisherigen Implementation, sowie auf die Unterstützung bei der Implementation für andere Medientypen sowie deren Integration verwendet. Innovationen bei der Enkodierung von PNGs gab es daher wenige.

### 2. Bisheriges Vorgehen (Aktualisiert: siehe 2.4, 2.6 und 2.7)
#### 2.1 Analyse / Versuch der Steganografie per ByteStream
PNGs sind in Abschnitte, sog. Chunks, aufgeteilt. Durch Einlesen der Bilddatei per InputStream kann man diese Chunks und ihre jeweiligen Header auswerten. Die Header der Chunks unterliegen einem bestimmten Standard, der unter anderem aussagt, ob der Chunk wichtig für die Bilddarstellung ist oder ignoriert werden kann.

Man kann einen ignorierten Chunk hinzufügen und in ihm verschlüsselt Nachrichten jeglicher Art unterbringen. Dies verändert das Bild in keiner Weise, ist bei genauerer Betrachtung der Datei jedoch leicht zu entdecken.

Dieses Vorgehen wurde daher verworfen.

#### 2.2 BufferedImage in Java
Mit BufferedImage bietet Java eine eigene Repräsentation von Bildern an, die (bei erfüllten Randbedingungen) in unterschiedliche Bildformate exportiert werden kann. Durch die Benutzung von BufferedImage wird uns die De- und Enkodierung der Formate abgenommen, die Werte einzelner Pixel können leicht abgefragt und gesetzt werden.

#### 2.3 Entwicklung eines Algorithmus zur Steganografie
Bei der Recherche bestehender Algorithmen zur Steganografie von Bildern besteht der am Häufigsten verwendete Ansatz darin, die Nachricht im niederwertigsten Bit jedes Farbkanals eines Pixels zu verschlüsseln. Das größte Problem bei dieser Methode ist die statistische Auffälligkeit der veränderten Pixel (z.B. häufiges Vorkommen gerader Zahlen in den Farbkanälen, Vielfalt eines bestimmten Farbkanals).

Zur Lösung dieses Problems sollte der Informationsgehalt je Pixel reduziert werden und die Änderung der Pixelfarbe möglichst gering und ungleichmäßig sein. Repetetive Muster werden so eher vermieden, wodurch das Auffinden einer versteckten Nachricht durch statistische Analyse erschwert wird.

Der entwickelte Lösungsansatz (im Weiteren als (Henk-)Algorithmus bezeichnet) ist [hier](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/PixelBit-base-logic/) zu finden. Erste Analysen mit Drittsoftware ergaben bei den hiermit manipulierten Bildern keine Auffälligkeiten.

#### 2.4 Verteilung der Information im Trägerbild (Aktualisiert)
>Sollte einem Angreifer ein manipuliertes Bild sowie der verwendete Algorithmus bekannt sein, könnte er die verschlüsselte Information relativ einfach auslesen, beginnend mit dem ersten Pixel (links oben).
>
>Durch pseudozufällige Verteilung der verschlüsselten Information im Trägerbild anhand eines *Seeds* kann man dieses Vorgehen erheblich erschweren. Ohne den korrekten Seed ist die Reihenfolge der verschlüsselten Bits nicht feststellbar. Außerdem sind die zur Verschlüsselung genutzten Pixel nun gleichmäßig über das Bild verteilt, wodurch die Manipulation statistisch weniger auffällig ist.
>
>Umgesetzt wurde dies mit der Methode Collections.shuffle(), der ein Objekt der Klasse Random mit gesetztem Seed übergeben wurde. Dies wird von einer vorsortierenden Klasse übernommen, die dem Verschlüsselungsalgorithmus die zu verwendenden Pixel sequenziell (ähnlich einem Iterator) anbietet. Diese Klasse kann, solange sie ein bestimmtes Interface implementiert, problemlos weitere (Aus-)Sortierungen vornehmen, um Verbesserungen (Abschnitt 4.3) unkompliziert umsetzen zu können.

*Anmerkung: Der Verweis auf den Abschnitt 4.3 ist nicht aktuell. Der Abschnitt ist nun unter 4.1 zu finden.*

Die "vorsortierende Klasse" im Text des ersten Zwischenberichts wird nun im Weiteren als **Overlay** bezeichnet und wird inzwischen sowohl bei Bild als auch bei Audio verwendet. Hier denken wir aktuell über eine Generalisierung nach, um Redundanzen zu vermeiden.

Es gibt nun mehrere Overlays, die die Auswahl und Reihenfolge der Pixel ihrer jeweiligen Logik entsprechend festlegen (siehe z.B. 4.1). Collections.shuffle(Random(Seed)) wird jedoch weiterhin zur Verteilung und Pseudorandomisierung genutzt.

#### 2.5 Verwendung eines Headers
Um sicherzugehen, dass ein zu entschlüsselndes Bild tatsächlich (entsprechend formatierte) Informationen enthält (Dekodierungskandidat), wird nun ein fester Header mitverschlüsselt, der auch Auskunft über die Anzahl der zu lesenden Bytes bereitstellt. Für die Kennzeichnung und Länge wird jeweils ein Integer verwendet. Die Wahrscheinlichkeit des zufälligen Auftretens der Headerkennzeichnung in einem unbehandelten Bild liegt bei 1/(2<sup>32</sup>). Wird die Menge der Dekodierungskandidaten sehr groß, sollten lieber 64 Bit zur Headerkennzeichnung verwendet werden, für die aktuell angenommene Menge reicht ein Integer jedoch aus.

#### 2.6 Bessere Integration in das Projekt / Tests (Aktualisiert: ehem 4.1)
> Zwichenbericht 1 4.1: Der Algorithmus wurde unter Verwendung des vereinbarten Interfaces in das Projekt integriert. Die Implementierung ist jedoch noch sehr grob und nur zu Testzwecken geeignet. Es existieren kaum Unit-Tests und das Exception-Handling muss noch deutliche Verbesserungen erfahren. Außerdem könnten ein paar Anpassungen am Interface dessen Benutzung erheblich vereinfachen (z.B. die Verwendung von InputStreams statt Byte Arrays als Methodenparamter zur Übergabe der Trägerbilder und Nachrichten).

Die Implementierung des Interfaces "Steganography" wurde erheblich verbessert. Der Code ist nun besser lesbar und die Verantwortlichkeiten einzelner Methoden und verwendeter Klassen deutlicher getrennt. Um die Integration neuer Algorithmen und Overlays zu vereinfachen (siehe auch 2.7), wurden Vererbung und Interfaces überarbeitet.

Das Werfen und Fangen von Exceptions erfolgt nun strukturierter und aussagekräftiger. Aktuell beschäftigen wir uns mit der Generalisierung spezieller Exceptions für die einzelnen Medientypen (Bild, Video, Audio).

Es wurden einige Tests ergänzt, allerdings sind die Tests längst nicht vollständig. Schwierigkeiten bestehen hier im Auffinden (oder Erstellen) aller möglichen Kombinationen von Bildformaten und -typen sowie im (dem hier stattfindenden Auswahlprozess geschuldeten) Fehlen von Dependency Injection in der Hauptklasse, was Mocking und UnitTesting erschwert.

#### 2.7 Bilder unterschiedlicher Farbtiefen (Aktualisiert: ehem. 4.2)
> Zwischenbericht 1 4.2: Die aktuelle Implementation des Algorithmus arbeitet ausschließlich mit Farbtiefen von 24 und 32 Bit. Bilder mit anderen Farbtiefen werden von der Implementation aktuell abgelehnt. Hier muss sich also noch weiter mit der Repräsentation solcher Bilder in BufferedImage beschäftigt und die Entscheidung gefällt werden, sie zukünftig zu unterstützen oder weiterhin abzulehnen.

Die Akzeptanz oder Ablehnung bestimmter Bildformate richtet sich nun nicht mehr allein nach ihrer Farbtiefe. Um die korrekte Funktionsweise des Algorithmus zu garantieren, wird nun genauer nach dem Typ (BufferedImage.TYPE) unterschieden. Falls der Typ des Bildes unterstützt wird, wird der korrekte Algorithmus ausgewählt und angewendet, ansonsten wird eine Exception geworfen.

Durch die Integration des Color Couple Algorithmus werden nun auch GIFs (8 Bit Farbtiefe, TYPE_BYTE_INDEXED) unterstützt. Die Integration erfolgte über Vererbung und Implementation von Klassen und Interfaces, die schon von den bisherigen Algorithmen und Overlays verwendet werden.

##### 2.7.1 Nutzung
Die Nutzung (durch Verwender der Bibliothek) ist hierdurch nicht betroffen, die Auswahl des Algorithmus erfolgt ohne externes Zutun.

### 3. Probleme
#### 3.1 Verknüpfung mit Kryptographie / Header-Problematik
Um der Möglichkeit, dass ein Angreifer trotz der Vorsichtsmaßnahmen die Informationen aus einem Bild extrahieren kann, sinnvoll zu begegnen, sollte die Information kryptografisch verschlüsselt werden. Die Frage ist, ob der in 2.5 angesprochene Header mitverschlüsselt werden sollte.

##### 3.1.1 Header verschlüsseln 
Da Kryptografie nicht in den Algorithmus integriert wird, muss der Header von außen gegeben werden, daher kann hier kein *fester*, vorgegebener Header verwendet werden. Der Verwender der Bibliothek müsste also selbst Maßnahmen zur Kennzeichnung ergreifen, sowie die Länge der zu entschlüsselnden Bytes angeben.

##### 3.1.2 Header nicht verschlüsseln
Wenn einem Angreifer Header, Algorithmus und Trägerbild bekannt sind, muss er zur Entschlüsselung der Informationen "nur" alle möglichen Seeds (Datentyp Long; 2<sup>64</sup> Möglichkeiten) durchgehen. Sobald er den korrekten Header auslesen kann, ist der Rest der Information auch in der richtigen Reihenfolge.

##### 3.1.3 Mögliche Lösung: Standard-Header nur optional
Man könnte dem Verwender der Bibliothek die Entscheidung überlassen, einen Standard-Header zu verwenden oder die benötigten Meta-Informationen selbst zu verwalten. Dies verkompliziert allerdings das Interface und muss daher durchdacht werden.

#### 3.2 Dateigröße (zu 4.2 und 4.3)
Trägerbilder werden durch die Verschlüsselung teilweise erheblich aufgebläht. Die Verschlüsselung von 10 Bytes kann eine Bilddatei von 1.279.547 Bytes (Original) auf 1.328.113 Bytes (verschlüsselt), also um 48.566 Bytes (3,8%) vergrößern. Bis jetzt auffällig (und auch logisch) ist, dass Fotos deutlich weniger aufgebläht werden als computergenerierte Bilder. 

Der Verlauf der Vergrößerung der Datei bei Verschlüsselung einer steigenden Anzahl von Bytes sollte untersucht werden. Außerdem sollten Gegenmaßnahmen gefunden werden, da die Dateigröße besonders im Hinblick auf soziale Netzwerke eine wichtige Rolle spielt.

### 4. Weiteres Vorgehen (Aktualisiert: [4.3ff &#8594; 4.1ff] und siehe 4.1)

#### 4.1 Verbesserungen am Algorithmus (Aktualisiert)
>Zwischenbericht 1 4.3: Auch nach Umsetzung von Lösungen der genannten Probleme (Abschnitt 3) sind noch diverse Verbesserungen am entwickelten Algorithmus denkbar, beispielsweise sollten einfarbige Flächen (besonders vollständig durchsichtige) nur an ihren Rändern manipuliert werden, um den Algorithmus gegenüber bestimmten optischen steganalytischen Verfahren robuster zu machen. Da dies rechnerisch einigermaßen aufwändig ist und die Kapazität der Bilder zur Aufnahme versteckter Informationen verringert, sollte darüber nachgedacht werden, solche Verbesserungen in der Bibliothek nur optional anzubieten.

Die Vorauswahl der zu ändernden Pixel durch ein Overlay ermöglicht die relativ einfache Anpassung des Verhaltens beim Enkodieren. Es wurde bereits ein Overlay erstellt, das alle vollständig durchsichtigen Pixel unverändert lässt. Der verschlüsselnde Algorithmus selbst bietet nun die Möglichkeit, die Anzahl der verwendeten Farbkanäle auszuwählen (intern, wird nicht nach außen angeboten). Sinnvoll voreingestellt ist, dass der Alphakanal unverändert bleibt, alle anderen aber benutzt werden.

##### 4.1.1 Nutzung
Da die Aufnahmekapazität für versteckte Nachrichten sinkt, je mehr Einschränkungen bei der Pixelauswahl gelten, sollen die Einschränkungen per Enum auswählbar gemacht werden (z.B. "all": Alle Pixel werden geändert, "ignore-invisible": Durchsichtige Pixel bleiben unverändert, etc.). Die Präsentation im Interface soll einfach gehalten sein, die unserer Meinung nach sinvollsten Einschränkungen sollen voreingestellt sein.

#### 4.2 Algorithmus besser beschreiben
Die bisherige Beschreibung des Algorithmus ist lediglich ein Entwurf und enthält z.B. noch keine Kennziffern der Steganalyse. Die Beschreibung sollte also vervollständigt werden.

#### 4.3 Seeds (String vs. Long)
Seeds werden aktuell als Longs übergeben, da die zur Verteilung der Nachricht verwendete Klasse (Random) Longs entgegennimmt. Man sollte über die Möglichkeit nachdenken, Seeds stattdessen von Strings repräsentieren zu lassen.

***

## JPEG und GIF (Selina Wernike)

## Allgemein
### JPEG
JPEG ist ein verlusbelastetes Datenformart mit einem starken Kompressionsalgorithmus. Der grad des Verlustes lässt sich bei der Kompression Parametrisieren (Qualitätsfaktor 1 = hoher Verlsut, Qualitätsfaktor 10 = niedriger Verlust)

**Die JPEG Kompression findet in fünf Schritten statt:**
1. Transformation aus RGB in einen geeigneten Farbraum(optional, verlustfrei)
2. Chroma Subsampling(verlustfrei)
3. Anwendung diskreter Cosinus Transformation(verlustfrei)
4. Quantisierung(verlust)
5. Entropiekodierung(verlustfrei)

### GIF (Anmerkung 11.12.2020)
GIF ist wie auch PNG ein verlustfreies Bildformat. Es kann Transparenz darstellen und Animationen erzeugen. Es kann 265 verschieden Farben darstellen(weniger als JPEG).
Im Gegensatz zu JPEG hat es eine 8 Bit Farbtiefe. Was hierbei zu beachten ist, ist das ein GIF eine Farbtabelle mit 256 Einträgen besitzt, welche von den 8 Bit Zahlen referenziert wird. Die Farben in der Farbtabelle sind mit 8 Bit pro Farbkanal(RGB) codiert.

## Bisheriges Vorgehen
### JPEG
1. Ansatz
* Zuerst wurde versucht die Bytes direkt in das Codierte JPEG Format einzubeten. Dies war jedoch nicht möglich, da durch die Kodierung kleine         Änderungen zu großen Bildfehlern führen können oder zu einem Fehler beim Einlesen des JPEGs.
2. Least Significant Bit(LSB)
* Im weiteren Verlauf wurde das JPEG mit Javas **BufferedImage** decodiert und anschlißend das LSB der einzelnen Farbwerte verändert.
3. Henk-Algorithmus
* Das Bild wurde mit dem **BufferedImage** decodiert und die Farbwerte mit dem Henkalgorithmus verändert.

### GIF (update 11.12.2020) 
Ein einzelnes GIF lässt sich wie andere verlustfreie Datenformate (z.B. PNG) mithilfe von **BufferedImage** auslesen und steganographisch bearbeiten. 

Mit einem animierten GIF ist dies nicht möglich.
Animierte GIFs können mit einem Zerlegungsalgorithmus in ihre einzelnen Frames aufgespalten werden. Diese Frames werden anschließend steganographisch bearbeitet und wieder zu einem animierten GIF zusammengesetzt.

Bisherige Implementierungen haben es möglich gemacht, dass Gif nach der Zerlegung ohne größere Bildfehler wieder zusammen zu führen. In den einzelnen Gif Frames können auch Informationen versteckt und herausgelesen werden. Dafür wurde der **Color Couple Algorithmus** genutzt. Hierbei geht der Algorithmus die Farbtabelle des GIF durch und speichert die Farbpaare mit ähnlichen Farbwerten und anderer Parität. Mit diesen Farbwerten werden die Daten mit Pixelbit versteckt und können später wieder decodiert werden.

```java
// parameter
int[] colorTabele; // global ColorTable of a GIF with ARBG values represented as Integer


// calculation
public Map<Integer,List<Integer>> getColorCouples(int[] colorTable) {
        Map<Integer, List<Integer>> colorCouples = new HashMap<>();
        for (int i = 0; i < colorTable.length;i++) { // algorithem seraches for similar colors to i
            List<Integer> couples = new ArrayList<>();
            boolean pixelIsOne = PixelBit.pixelIsOne(colorTable[i]);
            for (int j = 0; j < colorTable.length; j++) {
                if (i != j) {
                    //Check if the color is within the given color range
                    if (Math.abs(getRed(colorTable[i]) - getRed(colorTable[j])) <= 8) {
                        if (Math.abs(getGreen(colorTable[i]) - getGreen(colorTable[j])) <= 8) {
                            if (Math.abs(getBlue(colorTable[i]) - getBlue(colorTable[j])) <= 8) {
                                // Check if the colors have diffrent parity
                                if (pixelIsOne != PixelBit.pixelIsOne(colorTable[j])) {
                                    couples.add(colorTable[j]); // add the color to the list of couples
                                }
                            }
                        }
                    }

                }
            }
            if (couples.size() > 0) {
                colorCouples.put(colorTable[i],couples);
            }
        }
        return colorCouples;
    }

// Returns
Map<Integer, List<Integer>> colorCouple;// Integer: Color of current Pixel List<Integer>: Colors taht are similar to the key but have a diffrent parity
```

Für die Zerlegeung werden zwei Implementierungen genutzt. Die erste ist der Java ImageIO Reader. Dieser führt bei einigen GIFs zu einer IndexOutOfBounce Exception. In der zweiten Implementation wird daher die Klasse [GifDecoder](https://github.com/DhyanB/Open-Imaging) von Dhyan Blum für die Zerlegung benutzt.

## Probleme
### JPEG
Keine der genannten Ansätze kann für JPEG in der jetzigen Form umgesetzt werden. JPEG ist ein verlustbehaftetes Datenformat und daher können kleine Änderungen bei der encodierung verloren gehen.

### GIF (Update 11.12.2020)
Das größte Problem war einen alternativen Algorithmus zum enkodieren zu finden, da man mithilfe von Bufferd Image die Farbwerte nicht direkt ändern konnte.
Dafür wurde der **Color Couple Algorithmus** entwickelt, welcher dieses Problem umgeht.

Auch das Zusammenfügen der einzelnen Frames ist umständlich, da der Delay der einzelnen Frames in den Metadaten  verändert werden muss.

## Weiteres Vorgehen
### JPEG
* JPEG kommt im Moment nicht als mögliches Datenformat in Frage
* Eventuell lässt sich das JPEG in ein verlustfreies JPEG umwandeln, alledings ist es sehr wahrscheinlich, dass es beim Hochladen auf eine Social Media Seite erneut verlustbehaftet komprimiert wird. Das kann bei Bedarf nochmal getestet werden.
* Einen De- und Encoder schreiben der die Quantisierung der versteckten Daten umgeht. Dies ist sehr aufwendig und erfordert viel wissen um die Kompressionsalgorithmen hinter JPEG.
* Möglich ist es jedoch, so gibt es z.B das Programm [jphide](https://github.com/h3xx/jphs) um Dateien in einer JPEG Datei zu verstecken.

### GIF (Update 11.12.2020)
* Es muss getestet werden ein animiertes GIF zu zerlegen, die Payload über alle Bilder zu verteilen und dann wieder zusammenzusetzen. Kann die Payload danach wieder ausgelesen werden sind die Tests erfolgreich.
* Es kann ebenfalls versucht werden Farben zu ergänzen, wenn die Farbtabelle nicht voll ist.

***
## MP3 (Richard Rudek)
(zuletzt aktualisiert am 09.12.2020, siehe Markierungen)

### 1. Allgemein

Ich habe mich die letzten Wochen mit dem Verstecken von Bytes in Audioformaten und speziell in MP3-Dateien beschäftigt. Dabei habe ich zwei Ansätze herausarbeiten können:

#### 1.1. Erster Ansatz - Nutzen der Java Audioklassen

In Java gibt es Klassen, die dazu dienen Audiodateien einzulesen und abzuspielen. Hierbei bestehen aber einige Probleme:
1.  Diese Klassen dienen nur zum Einlesen des Formats, der Frameanzahl, des Encodings und ähnlichem. Diese Informationen reichen leider nicht aus, um Nachrichten zu verstecken.
2. Es gibt zwar einen AudioFileReader und -Writer, diese sind aber abstrakt und müssen demnach selbst implementiert werden.
3. Die Javaklassen unterstützen von den bekannten Audioformaten nur die .wav-Dateien. Diese enthalten nur die "Rohdaten" für die Tonspur(en) und sind deshalb relativ groß.

Zusammenfassend kann man also sagen, dass Audiosteganografie mit Hilfe der Audioklassen in Java keine Mehrwert im Vergleich zu einer eigenen Implementierung bringen. Deshalb habe ich diesen Ansatz verworfen.

#### 1.2. Zweiter Ansatz - Manuelle Bitänderung (mit MP3)

##### 1.2.1. Idee:
Die Idee hierbei ist, dass von einzelnen Bytes das letzte Bit (entsprechend der zu versteckenden Daten) geändert wird.

**Zusatz 09.12.2020:**
Dieses Vorgehen wird im Weiteren als **LSB-Algorithmus** bzw. **LSB-Changer**  (abgeleitet von **L**east-**S**ignificant-**B**it) bezeichnet.

Da man die Datei direkt verändert, wird keine Kompression durchgeführt, wie es z.B. beim Konvertieren einer WAV- in eine MP3-Datei der Fall wäre. Somit ist die verlustbehaftete Kompression des MP3-Formats zumindest beim Verstecken und Herauslesen irrelevant. Trotzdem kann die Nachricht natürlich beim Hochladen in ein soziales Netzwerk verloren gehen.

Um die Datei beim Verstecken der Nachricht nicht zu beschädigen, dürfen essentielle Bytes (Frameheader und Prüfsummen) nicht verändert werden. Es gilt also die **Datenbytes** des MP3s zu finden.


##### 1.2.2. Aufbau von MP3-Dateien:
Um die Datenbytes im MP3-Format zu finden, muss der Aufbau der Daei bekannt sein:
- MP3-Dateien bestehen aus vielen Teilen, sogenannten Frames. Jeder dieser Frames ist per Definition für 0,026 Sekunden Spielzeit verantwortlich.
- Ein Frame beginnt mit einem Header, der eine Länge von 32 Bit hat. Nach jedem Frameheader kann es eine Prüfsumme mit einer Länge von 16 Bit geben. Dies entscheidet sich am 16. Bit des Headers, sofern es gesetzt ist, folgt die Prüfsumme, andernfalls nicht.
- Die Header sind an elf führenden Einsen zu erkennen.
- Zusätzlich ist es möglich, dass am Anfang oder Ende der Datei, Metaddaten zu finden sind. Diese enthalten zum Beispiel den Titel oder das Album des Songs. Ob diese zu Beginn oder am Ende aufzufinden sind, hängt von der MP3-Version der Datei ab.
> Zusatz 09.12.2020: [Quelle zum Aufbau von MP3-Frames](http://mpgedit.org/mpgedit/mpeg_format/mpeghdr.htm)

### 2. Bisheriges Vorgehen

Zuerst habe ich ausprobiert, wie man die MP3-Dateien am besten manipulieren kann. Dazu habe ich Methoden geschrieben, die Bytes einlesen und diese in Bitdarstellung umzuwandeln. Nun ist es mir möglich einzelne Bits von Dateien zu ändern.
Mit Hilfe dieser Methoden konnte ich, Nachrichten in ein beliebiges Bytearray schreiben und herauslesen. Prinzipiell lässt sich dieser Algorithmus auf jedes beliebige Bytearray anwenden (also nicht nur auf MP3).

#### 2.1. Overlays (Zusatz 09.12.2020)

Das Verstecken und Herauslesen des Bytearrays erfolg nun mit Hilfe eines **Overlays**. Ein Overlay sorgt dafür, dass dem eigentlichen LSB-Changer die entsprechenden Bytes wie bei einem Iterator mit `overlay.next()` hereingereicht werden.

Vorteile bei diesem Vorgehen:
1. Der eigentliche LSB-Algorithmus ist nur für das Ändern der Bits zuständig, während das Heraussuchen der Datenbytes von einem Overlay übernommen wird.
2. Das Overlay ist austauschbar. Momentan gibt es zwei Implementierungen, das **MP3SequenceOverlay** und das **MP3ShuffleOverlay**. Beide sind dafür zuständig die Datenbytes in dem Bytearray zu finden und bereitzustellen. Das Shuffleoverlay ermöglicht einen höheren Sicherheitsgrad, da die Reihenfolge der Bytes abhängig von einem Seed randomisiert wird. Dies wird mit der Javamethode `Collections.shuffle(liste, new Random(seed))` ermöglicht.

### 3. Probleme

#### 3.1. Herausforderungen bei MP3-Dateien:
Eine Herausforderung besteht nun beim Finden der einzelnen Frameheader, da diese nur anhand der elf führenden Einsen zu erkennen sind. Im Header selbst gibt es auch keinen Teil, der etwas zur Framelänge aussagt.
Außerdem kann es sein, dass die Datei mit Metadaten beginnt.

Man kann sich also weder darauf verlassen, dass die Datei mit einem Frameheader beginnt, noch kann man sich sicher sein, dass die ersten elf Einsen, die man findet, wirklich einen Header ankündigen (könnten Teil der Metadaten sein).

#### 3.2. Lösung der Probleme:
Beide Probleme lassen sich lösen, wenn man sich Kandidaten für Header sucht und diese mit der MP3-Spezifikation abgleicht. Sollten alle Felder mit Werten besetzt sein, die dem Standard entsprechen, kann man sich sehr sicher sein, dass man den ersten Frameheader identifiziert hat.

##### 3.2.1. Finden eines (des ersten) Headers:
Gesucht ist die Bitfolge für einen Header: 11111111 111xxxxx xxxxxxxx xxxxxxxx
1. Man sucht also ein Byte, welches dem binären Wert 11111111 entspricht. Java nutzt das Zweierkomplement zur Darstellung von Bytes. Ein Byte, bei dem jedes Bit gesetzt ist, entspricht in Java also dem dezimalen Wert -1.
2. Wenn man eine -1 gefunden hat, holt man sich das folgende Byte und wandelt es in Bits um. Sind die ersten drei Bits gesetzt, hat man einen potentiellen Frameheader gefunden.

**Zusatz 09.12.2020:**

3. Nun gleicht man die folgenden Bits mit der MP3 Spezifikation ab. Dort gibt es einige Felder, die invalid Zustände ergeben.

Ab dem zweiten Header wird das Verfahren etwas leichter, da man sich die Länge des Frames errechnen kann. Im Header gibt es zwar keine Framelänge, dafür aber eine Bitrate, die für diesen Frame konstant ist. Da jeder Frame 0,026 Sekunden lang ist, würde man z.B. bei einer Bitrate von 128 Kilobit pro Sekunde eine Länge von 416 Byte erwarten.

##### 3.2.2. Beispielrechnung zur Framelänge: (Korrigiert 09.12.2020)
Man kann den nächsten Header sehr eifnach finden, indem man die Framelänge des vorigen Frames errechnet.
- Zuerst habe ich angenommen, dass die Framelänge wie folgt berechnet wird:

```
Falsche Rechnung aus Zwischenbericht 1:
- gegeben:
	- konstante Framezeit = 0.026 Sekunden = 26 Millisekunden
	- Bitrate = 128 Kilobit pro Sekunde = 128.000 Bit pro Sekunde = 128 Bit pro Millisekunde
- Rechnung:
	- 128 Bit pro Millisekunde * 26 Millisekunden = 3328 Bit
	- 3328 Bit / 8 = 416 Byte
- Ergebnis:
	- nach dem Frameheader, mit der Länge 4 Byte (evtl. +2 Byte Prüfsumme) hat, folgen 416 Datenbytes
```

- Die Framelänge ist aber auch von der Samplingrate und dem Layer der MP3-Datei abhängig. Zusätzlich kann es sein, dass ein Frame ein Padding besitzt. Diese Informationen lassen sich alle aus dem Frameheader herauslesen und sind für die Berechnung der Framelänge nötig:

```
- gegeben:
	- Framezeit = 0.026 Sekunden
	- Bitrate = 128.000 Bit pro Sekunde
	- Samplingrate = 44100 Hz
	- Padding:
		bei Layer 1 = 4 Byte
		bei Layer 2 und 3 = 1 Byte
- Rechnung:
	- Layer 1:
		Framelänge = (12 * Bitrate / Samplingrate + Padding) * 4
			= (12 * 128.000 / 44100 + 4) * 4
			= (38,8) * 4		| es wird abgerundet, da hier eine ganzzahlig Division stattfindet
			= 152 Byte
	- Layer 2 und 3:
		Framelänge = 144 * Bitrate / Samplingrate + Padding 
			= 144 * 128.000 / 44100 + 1
			= 417 + 1		| es wird abgerundet, da hier eine ganzzahlig Division stattfindet
			= 418 Byte
```

Trotzdem sollte man diesen Header wieder analysieren, damit man sicher sein kann, dass der Frame valide ist. Außerdem findet man bei der Analyse heraus, unter welcher Bitrate der nächste Frame läuft, was zum Identifizieren des nächsten Frames nötig ist.

### 4. Weiteres Vorgehen (Korrigiert 09.12.2020)

> Geplant ist nun dem Dateiformat (vorerst nur von MP3) entsprechend, die Datenbytes zu finden und diese zu modifizieren. Dazu müssen bei MP3, wie schon beschrieben, die einzelnen Frames identifiziert werden.
Das Problem bei diesem Vorgehen ist, dass die Nachricht sequentiell versteckt wird. Um das zu unterbinden, kann man die Nachrichtenbits verteilen. Ein Algorithmus dazu wurde von Henk Lubig und mir entworfen. Dieser wird beim Verstecken in PNG-Bildern genutzt und ist dementsprechend von Herrn Lubig erklärt worden.
Zusätzlich ist noch geplant, den Algorithmus für weitere Audioformate zu realisieren (z.B. FLAC oder WAV).

Die nächsten Schritte sind:
- Testen mit .mp3-Dateien beenden
- Dokumentation
- Sofern die Zeit ausreicht Unterstützung für .flac-Dateien (+ testing)

***

## Video (Enrico Gamil Toros de Chadarevian)

## Allgemein

### Begriffs Erklärung

#### Video Formate

Ein Video Format besteht normalerweise aus ein Video Container der jeweils aus Video-Containerformate und Audio-Containerformate.

#### Video Container

Video Container beinhalten eine Sammlung von Video, Audio und Text. Allgemein gesagt, ein Video Container legt eine Datenstruktur fest um mehrere multimediale Inhalte zu speichern. Container sind Standardisiert um zu definieren welche Containerformate im Container erlaubt sind.

Beispiel dafür wäre MPEG-4 Part 12 Format mit File Extension .MP4 und Video Format H.264.

#### Codecs

Um Containerformate zu lesen und schreiben werden so genannte codecs benutzt. Codecs sind Programme oder Hardware die z.B Video oder Audio Dateien lesen (decodieren) und schreiben (encodieren) können.

#### Video (Container)Formate

Es gibt eine Reihe von Video Format.

Zum Beispiel innerhalb eines MP4 Container dürfen unteranderem diese Video Formate benutz werden:

* HEVC/H.265

* MPEG-4

* AVC/H.264

### MP4 (H.264) - Verlustbehaftete Video Formate

Die meisten Video Formate legen irgendwelche Methoden fest um Video zu komprimieren, da ohne Komprimierung dieses sehr schnell zu sehr große Daten führen würde. Die meisten Codec sind Verlustbehaftet und einer der meist benutze davon ist der H.264 Codec.

Wegen die [hier](#mp4-h264-verlustbehaftete-video-formate) erwähnten Gründen habe ich mich aber entschieden diese Route nicht mehr zu folgen.

### AVI (CorePNG) - Verlustfreie Video Formate

Es gibt aber auch (wenige im Vergleich) Video Formate die verlustlos sind. Zum Beispiel FFV1, RGB 4:4:4 und CorePNG.

CorePNG kann in einem AVI Container gespeichert werden, und sehr einfach mehrere Bilder zu einem Video enkodieren. Dieser Codec ist auf dem Bildkompressionsformat PNG basiert, das heißt jedes Einzelbild (Frame) wird dabei als PNG komprimiert.

Alle Frames könne mit einer Farb Bit-tiefe von 24 enkodiert werden, was in unserm Fall es ermöglicht "Henks-Algorithmus" zu anwenden um das Payload Steganographisch zu Encodieren.

## Bisheriges Vorgehen

### Enkodierung

**Enkodierung schritte:**

1. Video -> Frames

2. Frames -> BufferedImage

3. BufferedImage -> Henk Algo

4. Encoded Pictures -> Video

Ein Video wird ausgelesen und als byte[] interpretiert. Mittels FFmpeg wird das Video zu unterschiedliche Streams dekodiert, alle Streams außer Video und Audio streams werden ignoriert. Audio Stream wird als temporäre Datei gespeichert.

Ein so genanntes Frame consumer liest aus dem Video Stream die einzelnen Frames aus und konvertiert diese zu BufferedImage. Die einzelne Bilder werden dann durch den "Henk-Algorithmus" enkodiert. Die enkodierten Bilder und das originale Audio stream werden dann durch den Video Encoder wieder zu einem Video enkodiert. Zum Enkodieren wird das CorePNG codec benutzt.

#### Verteilung des Payload
Um das Payload in den einzelnen BufferedImage zu enkodieren musste ich einen Verteilungs Algorithmus schreiben. Ich habe bis jetzt ein einfaches sequenzielles Verteilungs Algorithmus implementiert, der das Payload vom ersten Frame an hintereinander in "chunks" zerteilt bis das Payload komplett zerteilt wurde. 

### Dekodierung

**Dekodierung schritte:**

1. Video -> Frames

2. Frames -> BufferedImage

3. BufferedImage -> Henk Algo -> Payload

Steganographisches Video wird ausgelesen und als byte[] interpretiert und wie bei der Enkodierung dekodiert. Die einzelnen Bilder werden dann durchs „Henk-Algorithmus“ dekodiert. Alle bytes die dekodierte werden, werden zusammen gefugt. Liste der unterstützte Video Formate [hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders).

### Performance

Da die Steganographische De- und Enkodierung abhängig von der Video Auflösung und framerate auch sehr lange dauern kann, habe ich mich lange mit der Performance Optimierung beschäftigt. 
Das erste was ich natürlich implementiert habe ist multi-Threading. Eine sehr Interessante klasse dafür ist die ExecutorService Klasse. Es folgt ein Beispiel welches die Enkodierung demonstriert.
Man definiert als erstes ein festes Pool an threads:
``` java
ExecutorService taskExecutor = Executors.newFixedThreadPool(maxDecodingThreads);
```
Der ExecutorService kann Callables oder Runnables in separate Threads ausführen, Callables haben ein rückgabewert während Runnables nicht. Ich definiere eine Liste aus Callables die für jedes Frame das jeweilige Payload Chunk enkodiert:
``` java
//Make list of callable tasks that will be run by threads  
List<Callable<byte[]>> taskList = new ArrayList<>();  
for (int i = 0; i < imageList.size(); i++) {  
  int finalI = i;  
    
  //Each thread encodes a single image and returns result  
  taskList.add(() -> {  
                if (payloadChunk.get(finalI) != null) {  
	                //ImageSteg is not threads safe yet, so need to make an instance for each thread  
			ImageSteg steganography = new ImageSteg();  
			return steganography.encode(imageList.get(finalI), payloadChunk.get(finalI), seed);  
		} else {  
                    return imageList.get(finalI);  
		}  
            }  
    );  
}
```
*Code Beispiel eingefügt da ich es sehr Interessant fand*

Alle Callables werden in separaten threads ausgeführt und das main thread wartet auf die Rückgabe aller.
Default wird eine Single-Threaded Variante benutze, man kann aber per Aufruf der Methode *videoSteg.setMaxDecodingThreads* multi-Threading einschalten.

Eine weitere Optimierung die implementiert wurde, ist alle Output streams "In-Memory" zu halten und keine Artefakte in der Festplatte geschrieben. Das Resultat der Enkodierung wird auch als byte[] gegeben um eine weitere "In-Memory" Verarbeitung zu ermöglichen.

## Probleme

Verlustbehaftete Formate sind natürlich die einzige Formate die die meisten Social Medias unterstützen, da ja Speicher (leider) nicht kostenlos ist.

Die meisten Social Medias transkodieren verlustlose Formate zu mp4 Containers mit H.264 codec oder H.265 (Beim Testen der bis jetzt implementierte Variante mehr als 80% Verlust der enkodierte Informationen gefunden). 

### Lösungen

Eine mögliche Lösung wäre die Steganographische Videos auf eine Could-Platform hochladen und link dazu auf Social Medias posten.

## Weiteres Vorgehen

H.264 kommt im Moment nicht als mögliches Datenformat infrage, möglicherweise aber als Bachelorarbeit 😃
Ich würde in den kommenden Tagen:
 * ein besseres Verteilung Algorithmus implementieren der nicht sequentiell das Payload schreibt sondern semi-Random.
* ein Logger implementieren zum debuggen
* ein Progress Listener zum abfragen des Status des de- und enkodieren
***
# Social Media API' s
## Imgur (Mario Teklic)

## Allgemein

Imgur ist ein Filehostingdienst sowie "eine kommentargetriebene Soziale Gemeinschaft".
Nutzer können Bilder unter Angabe von Hashtags und Beschreibungen hochladen und der Öffentlichkeit zur Verfügung stellen.
Der Upload geht auch anonym. Nachteil ist dann aber, dass man das Bild nicht publizieren kann und es somit durch die Suche nicht auffindbar ist.
Der Dienst bietet eine API an.
https://api.imgur.com/
Es ist nötig, eine App auf Imgur zu erstellen, um requests auf die API zu machen.
Die API ist gut dokumentiert und bietet sehr viele Endpunkte, welche für unsere Zwecke ausreichend sind.

## Funktionen
### Anmelden
Anmeldung funktioniert über OAuth2. Wurde in der Android App implementiert. Mehr dazu unter Android App Unterpunkt.

```java
//Setup
SocialMedia socialMedia = new Imgur();
socialMedia.setToken(new Token("e1e5f0ff327cb45aa5440f456297317cbcb77859", 100));
```
Der Accesstoken wird im Imgurobjekt gesetzt, welche das öffentliche posten ermöglicht.

### Posten
Posten in Imgur ist auch für anonyme Benutzer möglich, welches sich die SocialMedia Implementation von Reddit zu nutze macht. (Siehe Reddit)

Möchte man öffentlich posten, benötigt man einen validen Accesstoken.
Zunächst lädt man ein Bild hoch:
```java
public boolean postToSocialNetwork(byte[] media, String keyword);
```

Anschließend wird nach erfolgreichem hochladen das Bild öffentlich gemacht:
```java
private boolean shareWithCommunity(ImgurPostResponse postResponse, String keyword);
```
Die ImgurPostResponse wird durch den post-request in der Methode postToSocialNetwork() generiert und an die Methode
shareWithCommunity() weitergeleitet.

### Suchen
Auf Imgur ist das Suchen auch ohne Accesstoken möglich.
Es wird bei jeder Suche pro Keyword der Timestamp des letzten gefundenen Posts gespeichert.
Bei der nächsten Suche werden die Suchtreffer dann zunächst sortiert und alte Elemente anhand der Timestamps eliminiert.

```java
    @Override
    public List<byte[]> getRecentMediaForKeyword(String keyword) {
        return Optional.ofNullable(this.imgurSubscriptionDeamon.getRecentMediaForSubscribedKeywords(keyword))
                .orElseGet(Collections::emptyList)
                .stream()
                .map(entry -> BlobConverterImpl.downloadToByte(entry.getUrl()))
                .collect(Collectors.toList());
    }
```

Werden (neue) Einträge gefunden, werden diese direkt heruntergeladen und als byte[]-Liste zurückgegeben.
Falls keine gefunden werden, wird eine leere Liste zurückgegeben.

### Downloaden
Da vor dem downloaden sortiert und eliminiert wird, werden nur Daten heruntergeladen, welche Potenzial haben, neue verborgene Daten zu besitzen.

### Subscriben 

Imgur besitzt einen `ImgurSubscriptionDeamon`, welcher im wenn gewünscht, selbst definierten Intervall, im Hintergrund und in einem eigenen Thread, nach neuen Posts sucht. 
Der Deamon geht dabei jedes mit 

```java
@Override
public boolean subscribeToKeyword(String keyword);
```
persistierten Keywords in Imgur durch, lädt gefundene neue Posts herunter und kann diese als byte[]-Liste weiter zum dekodieren zurückgeben. 

Das Suchintervall lässt sich mit folgender Methode einstellen:

```java
public void listen(Integer interval);
```
Der Parameter `interval` ist hier in Minuten anzugeben.


## Weiteres Vorgehen

Es muss im Interface eine Methode zum einstellen des Suchintervalls geben, oder man einigt sich alle 5 Minuten zu prüfen.
Dadurch dass bei Reddit nicht direkt alles runtergeladen werden muss, sondern vorab geprüft werden kann, welche Bilder runtergeladen werden müssen,
wäre es völlig in Ordnung alle 5-10 Minuten zu prüfen.

Testing beenden.

## Update 12.12.2020

Neue Methoden:
`public abstract void unsubscribe();`

`public abstract String getApiName();`

`public abstract List<String> getAllSubscribedKeywords();`

Außerdem:
- Testing beendet.

***

## Reddit (Mario Teklic)

### Allgemein
Reddit ist ein Social Media Netzwerk, auf dem registrierte Nutzer Posts erstellen können.
Hier können dann Bilder und Links geteilt werden. Dies geschieht immer in einem "Subreddit".
Ein Subreddit repräsentiert praktisch eine Art Thema, zu dem sich Benutzer die etwas dazu beitragen wollen/können
Sachen posten können. 
Einen Subreddit können nur Accounts erstellen, welche älter als 30 Tage sind und welche ein bestimmtes Karma besitzen.
Karma kann gesammelt werden, indem Posts positiv bewertet werden. Posts können auch negativ bewertet werden.
Unter anderem ist bei einem Subreddit einstellbar, ob Nutzer z.B. Bilder posten können oder nur der Subredditeigentümer.
Subreddits werden unter dem Punkt Reddit, auch als Keywords oder Hashtags bezeichnet.
Reddit bietet eine API an, welche an einigen Stellen nicht allzu gut dokumentiert wurde und auch nicht immer 100% up-to-date ist.
[https://www.reddit.com/dev/api/](https://www.reddit.com/dev/api/)
Es ist nötig eine App auf Reddit zu erstellen, um requests auf die API zu machen.


### Funktionen
#### Anmelden
Anmeldung mit OAuth2 ist möglich und wurde in der Android App/in dem AAR realisiert.
Siehe mehr zur Android App unter dem Unterpunkt Android App.

#### Posten
Posten ist möglich, wenn man einen validen OAuth2 Token besitzt und dem Social Media Objekt hinzugefügt hat.

```java
//Setup
SocialMedia socialMedia = new Reddit();
socialMedia.setToken(new Token("8d62001c17c74e223cda94f9f86d00bca60f5009", 100));
````
Der erste Parameter ist ein OAuth2 Accesstoken, der zweite soll die Zeit darstellen, wie lange der Token noch valide ist.
Er kann ignoriert werden, da der Token automatisch nach 60 Minuten von der Android App refreshed wird.

Intern, benutzt das Redditobjekt, Imgur als Uploadservice.
Anschließend wird das Bild bei Reddit in einem Post verlinkt und erscheint dort als Bild, welches runterladbar ist.

Nachdem man das Setup ausgeführt hat (den Token zum SocialMedia Objekt hinzugefügt hat), kann man nun folgendermaßen Bilder posten:

```java
        //Carrier, Payload
        byte[] byts = BlobConverterImpl.downloadToByte("https://compress-or-die.com/public/understanding-png/assets/lena-dirty-transparency-corrected-cv.png");
        String payload = "This is a secret message which was built by ProjectStudiumSteganography";

        //Encode and Post
        sms.encodeAndPost(socialMedia, byts, payload.getBytes());
```

Zur Methode `encodeAndPost` wird es einen eigenen GitHub Artikel geben, sobald dort alle Funktionalitäten geklärt und implementiert wurden.

Der Loggerouput sieht während des Vorgangs folgendermaßen aus:

```
Dez. 08, 2020 11:56:01 VORM. apis.reddit.RedditUtil isImageUploadAllowed
INFO: Response Code: 200. No error.
Dez. 08, 2020 11:56:03 VORM. apis.imgur.Imgur uploadPicture
INFO: Successfull uploaded anonymously.
URL: https://i.imgur.com/AKrioOX.png
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Response code: 200
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Uploaded: https://www.reddit.com/r/test/comments/k928l6/hello_world/
```

Zunächst wird geprüft, ob beim ausgewählten Hashtag/Subreddit ein Upload vom Nutzer möglich ist.
Danach wird ein Bild bei Imgur anonym hochgeladen und schließlich bei Reddit gepostet.

#### Suchen
Gesucht werden kann anonym in jeglichen Subreddits. Hierfür ist kein Token notwendig.
Bei jeder Suche wird (pro Keyword/Hashtag/Subreddit) der Timestamp des letzten gefundenen Posts gespeichert.
Anhand dieses Timestamps, wird bei der nächsten Suchen geprüft, ob neue Posts vorhanden sind oder nicht.

#### Downloaden
Downloaden ist ebenfalls auch für Nutzer ohne Token möglich.
Es werden nur Medien heruntergeladen, welche nach sortieren und eliminieren während der Suche (siehe Vorgang während einer Suche), übrig bleiben.

```java
socialMedia.getRecentMediaForKeyword(keyword);
```
Über diesen Aufruf wird nach neuen Posts zu einem Keyword in Reddit gesucht.
Anschließend wird dekodiert und je nachdem wie das Ergebnis ausfällt, die verborgene Nachricht ausgegeben
```java
Dez. 08, 2020 3:05:39 NACHM. socialmediasteganography.SocialMediaSteganographyImpl searchForHiddenMessages
INFO: Decoded successfully.
Hidden message was: This is a secret message which was built by ProjectStudiumSteganography
```

#### Subscriben
Zum Subscriben besitzt das Redditobjekt ein `RedditSubscriptionDeamon`, welcher stets im Hintergrund und in einem eigenen Thread läuft. Somit wird nichts blockiert.
Er wird mit einem `ScheduledExecutorService`, alle 5 Minuten (falls nicht anders eingestellt) ausgeführt und prüft dann in Reddit, ob es irgendwelche neuen Posts zu den gespeicherten Keywords gibt.

Zum hinzufügen eines Keywords und starten des Suchintervalls, muss folgendes aufgerufen werden:

```java
@Override
public boolean subscribeToKeyword(String keyword);
```

Zum einstellen des Suchintervalls kann folgende Methode aufgerufen werden:

```java
public void listen(Integer interval);
```

Das Interval ist hier in Minuten anzugeben.

### Probleme

Der Upload Vorgang war nicht ersichtlich durch die Dokumentation. Es gibt wohl Wege, direkt auf Reddit hochzuladen.
Diese sind aber nicht dokumentiert und somit wohl eventuell auch nicht vorgesehen.
Alternativ durch Imgurupload sehr gut handhabbar.


### Weiteres Vorgehen
Es muss im Interface noch eine Methode zum einstellen des Suchintervalls geben, oder man einigt sich alle 5 Minuten zu prüfen.
Dadurch dass bei Reddit nicht direkt alles runtergeladen werden muss, sondern vorab geprüft werden kann, welche Bilder runtergeladen werden müssen,
wäre es völlig in Ordnung alle 5-10 Minuten zu prüfen.

Testing beenden.


Neue Methoden:
`public abstract void unsubscribe();`

`public abstract String getApiName();`

`public abstract List<String> getAllSubscribedKeywords();`


***

## Instagram (Mario Fenzl)
### Allgemein

  Instagram ist eine von Facebook betriebene Platform auf der Privatpersonen so wie 
  Unternehmen Bilder und Kurze Videoclips teilen können.
  
  Instagram bietet 2  verschiedene APIs an
  - ##### Instagram Graph API (Die für unser Projekt relevantere):
    
    Speziell für Business und Creator Konten um Einblicke in ihre eigenen Interaktionen zu bekommen.
    Wird unter anderem verwendet zum Abrufen und Verwalten öffentlicher Fotos und Videos, Abrufen von Bassidaten anderer
    Businesskonten und vor allem der Suche nach Medien mit bestimmten Hashtags.
  - ##### Instagram Basic Display API (irrelevant für dieses Projekt):
    
    Die Basic Display API dient normalen Nutzerkonten zum Abrufen von Profilen und deren Beiträgen.
    
### Funktionen
#### Anmelden
Die Anmeldung bei Instagram erfolgt über OAuth2
#### Posten
Das Posten von Beiträgen auf Instagram ist nur über die offizielle App möglich.

#### Suchen
Zur Suche nach Beiträgen mit Hashtags müsste die Anwendung einen Review-Prozess durch Facebook durchlaufen
und unter Umständen darüber Verträge mit Facebook geschlossen werde

### Probleme
Aufgrund der Tatsachen dass das Posten von Medien nur über die offizielle App möglich ist und zum Suchen 
von Beiträgen mit bestimmten Hashtags extra Verträge mit Facebook geschlossen werden müssten wurde die 
Verwendung von Instagram für dieses Projekt verworfen.

***

## Tumblr (Mario Fenzl)
### Allgemein
Informationen zur API:
Tumblr ist eine Platform für Blogs mit der Möglichkeit verschiedene Dateiformate zu posten.

Die Base URL für alle anfragen lauet https://api.tumblr.com. Um die API zu verwenden muss auf der Tumblr Homepage eine 
Anwendung registriert werden um den consumer_key und das consumer_secret zu erhalten welche für die Anmeldung und 
Authorisierung benötigt werden. Zusätzlich muss eine Callback-Url angegeben werden zu der der User nach erfolgter Anmeldung
umgeleitet wird. Um Anfragen an die API zu stellen bietet Tumblr verschiedene SDKs, unter anderem auch eine 
für Java namesn "Jumblr"
### Funktionen
#### Anmelden
Tumblr verwendet zur Anmeldung den OAuth-1 Standard. Für die Umsetzung des OAuth1 Authorization Flow wird die 
Bibliothek Scribejava(https://github.com/scribejava/scribejava) verwendet. 

Im ersten Schritt erhält man nach Angabe des Consumer-Key und -Secret einen unauthorisierten Request Token aus dem nun eine URL zur Authorisierung generiert wird
Unter der erhaltenen URL muss der User sich nun mit seinen Daten anmelden und die Anwendung authorisieren.
Der User wird nun zur angegebenen Callback URL weitergeleitet. An die Callback URL angehängt befindet sich der 
oAuth-verifier der zusammen mit dem Request Token nun gegen den endgültigen Acces Token getauscht werden kann.
#### Posten
Zum Posten wird das von Tumblr zur Verfügung gestellte Jumblr SDK verwendet. Unter Verwendung von Jumblr können ganz
einfach Posts erstellt und bei Tumblr geuploaded werden.
#### Suchen
Zur Suche wird ebenfalls Jumblr verwendet. Tumblr erlaubt nur die Rückgabe der letzten 20 Posts mit einem bestimmten Keword.
Da Jumblr nicht nur den Upload von Bild, Video und Audio Dateien ermöglicht sondern
bspw. auch reinen text und die Suche nach Keywords auch Kommentare und Antworten enthält werden die zurückgegebenen Posts
erst nach den richtigen Typen gefiltert und für die übrigen eine Short-URL zurückgegeben.
#### Downloaden
Der Download wird im weiteren Verlauf implementiert.



### Weiteres Vorgehen
Als nächstes kümmere ich mich um den Download der Bilder und eine sinnvolle Strategie zum regelmäßigen suchen nach Keywords
um trotz der maximal 20 Posts trotzdem alle relevanten zu erhalten (Stichwort möglichst seltene Keywords).

Testen abschließen

***

## Twitter API (Omar El-Issa)
### Allgemein
Informationen zur API:
Twitter ist eine Plattform die es einem erlaubt kurze Beiträge (Tweets) zu senden und zu empfangen. Die Tweets können bis zu 140
Zeilen lang sein und können außerdem Links zu relevanten Webseiten und Ressourcen beinhalten. Man kann anderen Users folgen, private Messages schreiben und dessen öffentlichen Posts betrachten.
Twitter bietet die die Twitter Developer Api an https://developer.twitter.com/en/docs/twitter-api. Sie ist sehr gut dokumentiert und die einzelnen nutzbaren Features sind ausführlich kommentiert.
Um die Twitter APi zu benutzen ist ein Developer Account nötig. Pro Benutzer muss eine Applikation erstellt werden. 

### Funktionen
### Anmelden
Das Anmelden funktioniert mit dem OAuth 1.0
```java
twitter.setOAuthConsumer("Consumer Key", "Consumer Key Secret");
```

```java
br = new BufferedReader(new InputStreamReader(System.in));
        while (null == accessToken) {
            System.out.println("Open the following URL and grant access to your account:");
            System.out.println(requestToken.getAuthorizationURL());
            System.out.print("Enter the PIN(if available) and hit enter after you granted access.[PIN]:");
            String pin = br.readLine();
```
Mit einem direkten Link kann dann der Accesstoken angefordert werden. 
### Posten
Posten funktioniert nach erfolgreicher Authentifizierung. 
```java
OAuthAuthorization auth = new OAuthAuthorization(conf);`
                ImageUpload upload = new ImageUploadFactory(conf).getInstance(auth);

                String url;
                if (ImagePath.length()>0) {
                    url = upload.upload(new File(ImagePath), Message);
                } else {
                    url = upload.upload(Message,null);
                }
```
In diesem Beispiel wird ein Bild gepostet welches sich in einem lokalen Ordners befindet.
### Suchen
Das suchen nach bestimmten Tweets oder Hashtags ist auch möglich, jedoch begrenzt. Es können maximal 300 Tweets oder Retweets in der Zeit von 3 Stunden gesendet werden. 
Tweets die älter als 9 Tage sind können nicht gesucht werden. Die Suchanfrage sollte auf 10 Schlüsselwörter limitiert sein.

```java
try {
            Query query = new Query("#goStegaSaiyajin");
            QueryResult result;
            result = twitter.search(query);
            List<Status> tweets = result.getTweets();
            for (Status tweet : tweets) {
                System.out.println("@" + tweet.getUser().getScreenName() + " - " + tweet.getText());
            }
```
Für das Suchen wird auch hier eine Authentifizierung benötigt. Danach gibt man in der Query den Hashtag bzw ein Wort oder eine ganze Wortguppe an, welches dann gesucht wird. 
### Downloaden
Funktioniert bis jetzt soweit, dass der Pfad des Formats manuell eingegeben werden muss um in zu downloaden.

```java 
HttpsURLConnection conn = (HttpsURLConnection) url.openConnection();
            InputStream is = conn.getInputStream();
            buf = new byte[conn.getContentLength()];
            while ((byteRead = is.read(buf)) != -1) {
                outStream.write(buf, 0, byteRead);
            }
```

### Weiteres Vorgehen

Das ausführliche Testen der einzelnen Datentypen, sowie das direkte Downloaden einer Datei über Twitter.

## Persistenz für API Keywords und Zeitpunkt der letzten Suchanfrage (Robert Dreyer)
Da nach einem Schließen der Anwendung die nicht konstanten Variablen der Klassen verloren gehen, müssen die Keywords auf denen ein Social Media subscribed wird persistiert werden.
Um zu vermeiden das bereits heruntergeladene Bilder/Videos etc. mehrfach heruntergeladen werden, wird zu jeder Abfrage an die jeweilige API auch der Zeitpunkt der letzten Suchanfrage gespeichert.
Das Format ist hierbei JSON.
Da es nicht möglich ist aus der Library heraus auf den Internen Speicher eines Android Gerätes zuzugreifen, muss der Nutzer der Library ein Interface JSONPersistentHelper Implementieren, welches Android spezifische Funktionen für den Zugriff realisiert. Eine funktionierende Beispiel Implementation dieses Interfaces ist bereits vorhanden(schreiben eines Strings im JSON Format in eine .json Datei / lesen und Rückgabe dieser .json Datei in einem String im JSON Format). Das Interface funktioniert als Schnittstelle zwischen dem Android Gerät und der JSONPersistentManager Klasse. Die implementierende Klasse muss Zugriff auf den Context der Activity haben.

Der JSONPersistentManager ist der Controller und ermöglicht das lesen und schreiben der persistierten bzw. zu persistieren Daten für die Library Internen Klassen.

Der JSONPersistentManager muss zum Start der Anwendung ein JSONPersistentHelper via Setter übergeben bekommen!
 
***

# Android Archive (Mario Teklic)
## Allgemein
Die Android Library soll praktisch als Authentication Manager dienen.
In der Library wird die Logik des OAuth2-flow für das spezifische Netzwerk (Bspw. Reddit, Imgur, Twitter, ...)
implementiert.

Da das OAuth2 Protokoll ein Refreshtoken vorsieht und der Accesstoken nach 60 Minuten ungültig wird, ist es nötig einen automatischen 
refresh durchzuführen.

## Aufbau
Der OAuth2 Flow ist im Prinzip bei allen Netzwerken ähnlich, unterscheidet sich aber in einigen entscheidenden Sachen, weshalb man nicht einfach eine einzige Implementation für alle Netzwerke nutzen kann.

Die Netzwerke fordern beispielsweise spezielle Parameter im request, welche in anderen wiederum nicht vorgesehen sind und woran ein request scheitern kann.

### Nötige Paramter 
Beim starten der App werden sogenannte `NetworkParcel`'s erstellt.
Jedes Netwerk hat ein NetworkParcel und jedes Parcel beinhaltet folgende Informationen:

Erstellt werden kann ein NetworkParcel folgendermaßen:

```java
np = new NetworkParcel.Builder()
                            .withNetworkName(networkName)
                            .withTokenInformation(tokenInformation)
                            .withAuthStrategy(new RedditAuthStrategy(authInformation))
                            .withSocialMedia(reddit)
                            .build();
```
* NetworkName (String) 
** Beispie: "reddit"

* TokenInformation (TokenInformation): 
* * Beinhaltet Token, AccessToken und RefreshToken sowieso den Key der zum speichern in SharedPrefs benutzt wird
* * Außerdem hat jeder Token einen Timestamp, welcher den Erstellungszeitpunkt/Empfangszeitpunkt darstellt.
* * Der Name des Netzwerkes
* * Es wird versucht, mit dem Key des Netzwerkes für die SharedPrefs, ein TokenInformation-Objekt wiederherzustellen. Wird keins gefunden, wird ein Objekt initial, nur mit dem Name des Netzwerkes erstellt:
```java
TokenInformation tokenInformation = getTokenInformationByNetworkNameFromSharedPref(network);
if (tokenInformation == null) {
   tokenInformation = new TokenInformation(network.replace(Constants.TOKEN_OBJ_SUFFIX, ""));
}
```
hierdurch wird automatisch im Constructor der Key für die SharedPrefs generiert.

* AuthStrategy 
* * Explizite Implementation vom AuthStrategy Interface, hier bspw. RedditAuthStrategy

* SocialMedia
* * Das SocialMedia-Objekt aus der Jar Library.
* * Da einem das NetworkParcel immer zur Verfügung stellt, kann man nach einem erfolgreichen refresh den Token im SocialMediaobjekt ändern und dann dem Nutzer zur Verfügung stellen.

Das NetworkParcel bündelt also jegliche Informationen und Funktionen, welche benötigt werden um einen Nutzer bei einem Netzwerk zu authentifizieren.
Alle NetworkParcels werden in einer Map gespeichert, wobei der Netzwerkname den Key der Map darstellt.

```java
this.parcelMap.put(np.getNetworkName(), np);
```

**Info:**
Jedes Model hat ein Builder Pattern, was die Übersicht beim erstellen erleichtern soll.

### Authentifizierungsflow
Da wie bereits erwähnt, jedes Netzwerk einen ähnlichen aber nicht gleiche Vorgang beim Authentifizieren hat, habe ich mich für ein Strategy Pattern entschieden, um unterschiedliche Implementationen für den Authentifizirungsflow zu ermöglichen.

Das Interface der Strategy sieht folgende Methoden vor, welche zwanghaft implementiert werden müssen.

```java
public interface AuthStrategy {

    /**
     * Represents the oauth2 authorization flow
     */
    View.OnClickListener authorize();

    /**
     * Represents the oauth2 access token & refresh token retrieving flow
     */
    View.OnClickListener token();

    /**
     * Represents the oauth2 refresh token flow
     */
    View.OnClickListener refresh();

    /**
     * @return Authorization information
     */
    AuthInformation getAuthInformation();

    void setAuthInformation(AuthInformation authInformation);

    /**
     *
     * @param context
     * @param network Example "reddit", "imgur", ...
     * @return Returns current token information for a specific network.
     */
    TokenInformation getTokenInformation(Context context, String network);

    /**
     * Stores the token information in the shared preferences.
     * @param context
     * @param tokenInformation
     */
    void applyTokenInformation(Context context, TokenInformation tokenInformation);
}
```

Es gibt eine `BasicAbstractAuthStrategy` Implementation, welche einige Methoden bereits vorab implementiert.
Die Basic Implementation, implementiert Runnable. 
Die überschriebene run-Methode sieht folgendermaßen aus:
```java
@Override
public void run() {
  View v = OAuthMainActivity.getMainActivityInstance().findViewById(R.id.dummyBtn);
  v.setOnClickListener(this.refresh());
  v.callOnClick();
}
```

Dadurch, kann am Ende einer Authentifizierung, ein Scheduled Thread erstellt werden, welcher immer nach 60 Minuten den Accesstoken automatisch erneuert.

Es muss je SocialMedia dann noch folgende Methoden implementiert werden:

```java
    @Override
    public abstract View.OnClickListener authorize();

    @Override
    public abstract View.OnClickListener token();

    @Override
    public abstract View.OnClickListener refresh();
```
Die Implementation muss die `BasicAbstractAuthStrategy` extenden.

### Automatischer Refresh

Ein OAuth2 Accesstoken ist 60 Minuten valide und kann dann durch den Refreshtoken erneuert werden, ohne dass der Nutzer selbst etwas machen muss.
Folgende Methode muss einmalig am Ende einer erfolgreichen bzw. am Ende der ersten erfolgreichen Authentifizierung aufgerufen werden:

```java
    public void addAutoRefreshTimer(String network, long timer) {
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        scheduler.schedule((Runnable) getParcelMap().get(network).getAuthStrategy(), timer, TimeUnit.MILLISECONDS);
        Log.i("MYY", "Auto refresh was set."
                + "\nNetwork: " + network
                + "\nMS: " + timer);
    }
```

Der Token wird dann automatisch erneuert.

Im Log sieht das dann folgendermaßen aus:

```
2020-12-08 15:11:51.808 8397-15032/de.berlin.htw.myapplication I/MYY: Alt: imgur -> 
    [Token: 2c34aa911c24ebe8c23f9740956c3d8482d81e77/1607096734401]
    [Access Token: 8a3eff9d532a946b806df5396bb3bc7d4986a699/1607433241402]
    [Refresh Token: 8a3eff9d532a946b806df5396bb3bc7d4986a699/1607433241402]
2020-12-08 15:11:51.809 8397-15032/de.berlin.htw.myapplication I/MYY: Neu: imgur -> 
    [Token: 2c34aa911c24ebe8c23f9740956c3d8482d81e77/1607096734401]
    [Access Token: e11a5f75dc190bec566159398aa9b2f4979d754b/1607436711805]
    [Refresh Token: e11a5f75dc190bec566159398aa9b2f4979d754b/1607436711805]
2020-12-08 15:12:01.109 8397-14759/de.berlin.htw.myapplication I/MYY: Auto refresh was set.
    Network: imgur
    MS: 3600000
```
Am Ende eines solchen refreshs, könnte man den Token im SocialMedia Objekt ersetzen oder man implementiert ein weiteres Observerpattern, worüber der Nutzer den aktuellen Token abholen kann.

## Umgesetzt
Jeglichen Funktionalitäten für Reddit & Imgur.

## Einbau in anderes Android Projekt
Die Jar Library wird in ein Android Projekt gepackt, welches zum Android Archive erstellt wird.
Dieses Android Archive kann der Nutzer nun in seine App einbinden und so die gesamte Implementation nutzen.
![Aufbau von Jar über AAR bis zur Benutzerapp](https://i.imgur.com/oQm7puS.png)

Die MainActivity muss folgendermaßen application-tag, im Manifest der App des Benutzers festgelegt werden, um diese öffnen zu können:

```
<activity android:name="de.htw.berlin.steganography.OAuthMainActivity"/>
```

## Bild der App
Das AAR besitzt auch ein Layout, welches in anderen Apps aufrufbar ist:

```java
Intent intent = new Intent(android.content.Intent.ACTION_VIEW);
intent.setComponent(new ComponentName("packagename//de.htw.berlin.steganography", "classname//de.htw.berlin.steganography.MainActivity"));
startActivity(intent);
```

![Android App](https://i.imgur.com/s3qf4N9.jpg)