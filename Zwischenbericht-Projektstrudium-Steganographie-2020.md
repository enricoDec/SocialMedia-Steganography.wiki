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
1. [Social Media API](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020/_edit#social-media-apis)
   1. [Reddit API & Imgur API](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020/_edit#reddit-api--imgurmario-teklic)
   2. [Instagramm API](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020/_edit#instagramm-apimario-fenzl)
   3. [Twitter API](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#twitter-apiomar-el-issa)
   4. [TikTok, YouTube und Dailymotion API](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#tiktok-youtube-und-dailymotion-apirobert-dreyer)
2. [Datenformate](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020/_edit#datenformate-steganografie)
   1. [PNG](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#png-henk-joas-lubig)
   2. [JPEG und GIF](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#jpeg-und-gif-selina-wernike)
   3. [MP3](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#mp3-richard-rudek)
   4. [Video](https://github.com/enricoDec/ProjektStudiumSteganography/wiki/Zwischenbericht-Projektstrudium-Steganographie-2020#video-enrico-de-chadarevian)
***

# Social Media APIs

## Reddit API & Imgur API (Mario Teklic)

### Momentaner Status:

**Reddit implementiert**

* OAuth2 Login
* Bilderupload
* Download
* Subscription* 

**Imgur implementiert**
* OAuth2 Login
* Bilderupload
* Download
* Subscription* 

**Imgur Todo:**
* Videoupload falls Steganographie in Videos realisiert wird.

_*Subscription als Hintergrund-Deamon: automatische Abfrage nach x (einstellbar) Minuten ohne Mainthread zu blockieren._


## Reddit

### Login

OAuth2, implementiert in unserer Android App/AAR
Nur für Posts nötig. Subscrubition und Download geht auch ohne.

### Suche

Man kann jegliche Seite mit dem Suffix ".json" bzw. "/.json" aufrufen. Dort sind dann jegliche Informationen im JSON Format.
So kann man dann also auch eine Suche auswerten, indem man den Suchlink mit .json aufruft und sich den body anschaut.
Dafür hab ich ein POJO geschrieben. Mit GSON wird der String dann zum Objekt geparsed.

### Download

Mehrere Downloadlinks im POJO verfügbar mit unterschiedlichen Auflösungen.
Dennoch ist im jedem Bild eine Komprimierung vorhanden.
Beispiel: Upload über Imgur 69.008 Bytes. Nach Posten auf Reddit und anschließenden runterladen 68.982 Bytes. Das sind 26 Bytes weniger.

### Posten

Möglich, indem man als Uploadplatform Imgur nimmt. Direkter Upload zu Reddit ist offiziell nicht möglich.
Bei Reddit wird das Bild dann als PNG oder JPG gespeichert (über Parameter einstellbar).
Posten nur mit gültigen Token also nur angemeldet möglich.
Posten in einigen Subreddits nicht erlaubt. Es wird vor upload geprüft, ob subreddit uploads zulässt.

### Subscriben

Subscriben über "Subreddit" möglich. In dem man alle x Minuten die neuesten x Posts auswertet und die Uploadzeiten vergleicht.

### Zugriffslimitierung

Pro User 30 API Signed-in-Requests pro Minute.

### Formate

JPG, PNG


## Imgur

### Login

OAuth2, implementiert in unserer Android App/AAR
Anmeldung zum posten nötig, wenn die Bilder über die Suche auf Imgur gefunden werden sollen.

### Suche

Möglich durch body auswerten. Es wird ein JSON String zurückgegeben. Dafür hab ich ein POJO geschrieben. Mit GSON wird der String dann zum Objekt geparsed.

### Download

1 Downloadlink im POJO verfügbar.

### Posten

Bild wird beim ersten mal posten komprimiert. Laut Diskussionen in Foren wird es von png zu jpg konvertiert und dann wieder als png zur Verfügung gestellt.
Aufgefallen ist mir, dass wenn man ein Bild 1x hochlädt, danach runterlädt und dieses Bild dann wieder hochlädt, keine Komprimierung mehr stattfindet.
Upload auch Anynom also ohne Anmeldung möglich. Dadurch können die Bilder auf Imgur aber durch die Suche nicht gefunden werden. Dennoch praktisch, da ich die Uploadfunktion bei Reddit benutze, da dort offizell kein Uploadentpoint angeboten wird.

### Subscriben

Subscriben über die Suche bzw. Suchanfrage möglich. In dem man alle x Minuten die neuesten x Posts auswertet und die Uploadzeiten vergleicht.

### Zugriffslimitierung

50 Bilder pro Stunde. (Ich denke 50 Bilder/Videos pro Stunde, das genau wurde aber leider nicht angegeben.)

### Formate 

JPEG, PNG, GIF, APNG, TIFF
MP4, MPEG, AVI, WEBM, quicktime
x-matroska, x-flv, x-msvideo, x-ms-wmv 

TODO:
Implementierung von Videouploads. Dafür wäre eine Anpassung am Interface notwendig, bei der man das gewünschte Format als Parameter übergibt.

***

## Instagramm API(Mario Fenzl)


### Grundsätzliches

Instagram Graph API dient hauptsächlich der Verwaltung und Analyse einer eigenen Business/Creator Seite.
Verwendung der Graph API nötig um nach hashtags suchen zu können. 

### Requirements

- Instagram Business/Creator Account um Graph API nutzen zu können
- Facebook Seite welche mit dem Instagram Account verknüpft is
- Facebook developer account mit Zugriffsrechten zur Facebook Seite
- Registrierte Facebook App
- entwicklungs/live - Modus -> App Review für Livebetrieb
- in Entwicklungsmodus braucht jeder user Rolle in der App
- manche Funktionalitäten (hashtag media suche) nur nach App Review verfügbar


### Login

Login nur möglich über Facebook Login Maske
- manuell erstellt: nur für webapps -> redirect uri benötigt 
- android: facebook stellt sdk mit login button und funktionalität bereit


### Hasttag suchen und folgen


#### Suchen

- maximal 30 einzigartige Hashtags während laufender 7-Tage Periode
- Access Token eines Nutzers mit Zugriffsrechten der verknüpften Facebook Seite
- gibt hashtag id zurück

#### Mit Hashtag Id suche nach Recent Media

- nur öffentliche Bilder und Videos
- nur Posts innerhalb der letzten 24 Stunden vor Anfrage
- Antwort Array mit IG Media Objekten,  50 Einträge pro Seite, rest paginiert

- "Instagram Public Content Access" benötigt -> erst nach erfolgreicher App Review
- Zusätzlich Business verification erforderlich, evtl. müssen spezielle Verträge unterschrieben werden

#### Zugriffslimits

200 Anfragen pro User und Pro Stunde
-> Bsp. 8 User = 200*8/Stunde = 1600/Stunde
egal welcher User wie viele Anfragen macht also z.B. 7 machen keine und einer 1600


## Posten

nur möglich über Android Intent der zur App verweist

#### Formate

- Bilder: JPEG, GIF, PNG
- Videos: MKV, MP4

#### Größe

- Bilder: 640x640 keine komprimierung, dennoch unterschiede im Bild
- Videos: min. 3 sekunden / max 100 sekunden

---

## Twitter Api(Omar El-Issa)

## Allgemein
1. Um die Twitter Api zu benutzen brauchen wir einen Developer Account. 
2. Nach dem erfolgreichen erstellen des Accounts erstellen wir unter der URL:https://dev.twitter.com/apps eine Applikation, setzten die Einstellung auf 'Read, Write and Access direct messages' und erhalten dann 2 Keys. 
Einen API Key und einen Secret Key. 
3. Durch die 2 Keys generieren wir den Access Token und den Access Token Secret, durch die wir die möglichkeit 
haben über Twitter zu posten. 
Außerdem benutzen wir die Twitter4j Bibliothek-> Twitter4J twitter4j-core-3.0.5.jar zu den dependencys hinzufügen.

## Post a Tweet 
Die Twitter4J Bibliothek ermöglicht es einfacher als mit der Twitter REST API Tweets zu posten. Man kann nicht nur Texte, sondern auch Bilder und Videos posten, wobei es ein Limit bei der Größe der Medien gibt.



### Media Typ & max Größe
* Image 5 MB
* GIF 15 MB
* Video 15 MB

## Searching a Tweet
Das suchen nach bestimmten Tweets oder Hashtags ist auch möglich, jedoch begrenzt.
### Einschränkung
* maximal 300 Tweets oder Retweets in der Zeit von 3 Stunden
* Tweets die älter als 9 Tage sind können nicht gesucht werden
* Die Suchanfrage sollte auf 10 Schlüsselwörter limitiert sein
* Die Suchanfragen können auch auf Komplexität limitiert sein

![](https://user-images.githubusercontent.com/59344110/99554856-f6245280-29bf-11eb-9d76-f59e164084e1.jpg)
https://developer.twitter.com/en/docs/twitter-api/v1/tweets/search/guides/standard-operators

***

## TikTok, YouTube und Dailymotion API(Robert Dreyer)

## TIKTOK
- keine API = nicht möglich

## YOUTUBE-API 
### Allgemein
- nicht möglich durch reine API Nutzung -> 3rd Party notwendig bei download 
- Youtubes interne Komprimierung problematisch
- konvertiert anscheinend alle Videos zu MP4

### 1) upload (nicht implementiert)
- komprimiert MP4 und in MP4 enthaltene MP3 -> Video muss so steganographiert werden das die Komprimierung keine Daten löscht  
- public upload von Videos via Youtube-API nur möglich mit Prüfung von google
 (public upload notwendig damit man die Videos überhaupt finden kann)(Prüfungsdauer 4-6 Wochen, ich habe keine Ahnung was hier die Kriterien sind, 
  man muss jedoch ein Video einsenden wie/wozu man den Upload verwendet : "Reichen Sie ein YouTube-Video ein, in dem gezeigt wird, 
  wie Sie die Daten aus diesen Bereichen in der Anwendung nutzen möchten.")
- falls Prüfung erfolgreich trotzdem relativ limitiert: Google gibt pro Tag 10 000 "Quotas" - 1 Upload kostet 1600 Quotas d.h. pro Tag maximal 6 Uploads (9600 Qoutas)
- upload titel muss relativ "einzigartig" sein um das video überhaupt auffindbar zu machen ( sonst wird nach meistgeklickten oder anderen Faktoren sortiert)

### 2) suche (implementiert)
- möglich via Youtube-API 
- begrenzt durch Quotas : 1 Search-Abfrage 100 Quotas also 100 Anfragen pro Tag
- suchwort/titel muss ziemlich genau dem upload titel entsprechen um gefunden zu werden 

### 3) download (implementiert)
- nicht gewünscht von Google daher auch keine API Lösung möglich -> 3rd Party notwendig -> Ich verwende dafür eine YT-Downloader Website (https://ymp4.download) 
	-"steife" Implementierung (falls die dafür verwendete Website ihre URLs, die Funktionsweise, ihre HTML response abändert, ganz ausfällt usw. 
         funktioniert der Download nicht mehr)
- rechtlich problematisch
- 3rd Party Ansatz via website "https://ymp4.download/" (schon funktionsfähig)
- es gibt keine pure Java Library mehr die das downloaden eines Youtube Videos übernimmt, ich habe bisher nur Android Projekte dazu auf GitHub gesehen diese jedoch noch nicht gelesen (weiterer möglicher Ansatz)



## Dailymotion
### Allgemein
- quasi 1:1 wie bei YouTube jedoch ohne die Prüfung bevor man Uploaden darf
- nicht möglich durch reine API Nutzung -> 3rd Party notwendig bei download 
- Dailymotions interne Komprimierung Problematisch
- konvertiert anscheinend alle Videos zu MP4

### 1) upload (noch nicht Implementiert)
- komprimiert MP4 und in MP4 enthaltene MP3 -> Video muss so steganographiert werden das die Komprimierung keine Daten löscht   
- falls Prüfung erfolgreich trotzdem relativ limitiert: ähnlich wie bei Youtube
- upload titel muss relativ "einzigartig" sein um das video überhaupt auffindbar zu machen ( sonst wird nach meistgeklickten oder anderen Faktoren sortiert)

### 2) suche (noch nicht implementiert)
- möglich via Dailymotion-API 
- begrenzt durch Quotas ähnlich wie bei Google
- suchwort/titel muss ziemlich genau dem upload titel entsprechen um gefunden zu werden 

### 3) download (noch nicht implementiert)
- nicht gewünscht von Dailymotion daher auch keine API Lösung möglich -> 3rd Party notwendig -> Ich verwende dafür eine Dailymotion-Downloader Website (https://ymp4.download/en4/dailymotion-video-downloader-mp4/) 
	-"steife" Implementierung (falls die dafür verwendete Website ihre URLs, die Funktionsweise, ihre HTML response abändert, ganz ausfällt usw. 
         funktioniert der Download nicht mehr)
- rechtlich problematisch
- 3rd Party Ansatz via website "https://ymp4.download/" (noch nicht Implementiert)
- es gibt keine pure Java Library mehr die das downloaden eines Dailymotion Videos übernimmt, ich habe bisher nur Android Projekte dazu auf GitHub gesehen diese jedoch noch nicht gelesen (weiterer möglicher Ansatz)

***

# Datenformate Steganografie

## PNG (Henk-Joas Lubig)

### 1. Allgemein
Zu Beginn des Projekts lag der Fokus ausschließlich auf dem PNG-Format. Da ein Bild dieses Formats verlustlos gespeichert wird, kleine Änderungen von Farben also erhalten bleiben, ist PNG nach wie vor ein guter Kandidat für die Steganografie.

Inzwischen können von unserer Implementation auch andere Bildformate unterstützt werden (Abschnitt 2.2), allerdings sollten wir uns weiterhin auf Formate mit verlustloser Speicherung / Komprimierung konzentrieren, da die Bearbeitung von Formaten mit verlustbehafteter Speicherung wahrscheinlich zu aufwändig ist, insbesondere im Hinblick auf die begrenzte Zeit dieses Projekts.

### 2. Bisheriges Vorgehen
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

#### 2.4 Verteilung der Information im Trägerbild
Sollte einem Angreifer ein manipuliertes Bild sowie der verwendete Algorithmus bekannt sein, könnte er die verschlüsselte Information relativ einfach auslesen, beginnend mit dem ersten Pixel (links oben).

Durch pseudozufällige Verteilung der verschlüsselten Information im Trägerbild anhand eines *Seeds* kann man dieses Vorgehen erheblich erschweren. Ohne den korrekten Seed ist die Reihenfolge der verschlüsselten Bits nicht feststellbar. Außerdem sind die zur Verschlüsselung genutzten Pixel nun gleichmäßig über das Bild verteilt, wodurch die Manipulation statistisch weniger auffällig ist.

Umgesetzt wurde dies mit der Methode Collections.shuffle(), der ein Objekt der Klasse Random mit gesetztem Seed übergeben wurde. Dies wird von einer vorsortierenden Klasse übernommen, die dem Verschlüsselungsalgorithmus die zu verwendenden Pixel sequenziell (ähnlich einem Iterator) anbietet. Diese Klasse kann, solange sie ein bestimmtes Interface implementiert, problemlos weitere (Aus-)Sortierungen vornehmen, um Verbesserungen (Abschnitt 4.3) unkompliziert umsetzen zu können.

#### 2.5 Verwendung eines Headers
Um sicherzugehen, dass ein zu entschlüsselndes Bild tatsächlich (entsprechend formatierte) Informationen enthält (Dekodierungskandidat), wird nun ein fester Header mitverschlüsselt, der auch Auskunft über die Anzahl der zu lesenden Bytes bereitstellt. Für die Kennzeichnung und Länge wird jeweils ein Integer verwendet. Die Wahrscheinlichkeit des zufälligen Auftretens der Headerkennzeichnung in einem unbehandelten Bild liegt bei 1/(2<sup>32</sup>). Wird die Menge der Dekodierungskandidaten sehr groß, sollten lieber 64 Bit zur Headerkennzeichnung verwendet werden, für die aktuell angenommene Menge reicht ein Integer jedoch aus.

### 3. Probleme
#### 3.1 Verknüpfung mit Kryptographie / Header-Problematik
Um der Möglichkeit, dass ein Angreifer trotz der Vorsichtsmaßnahmen die Informationen aus einem Bild extrahieren kann, sinnvoll zu begegnen, sollte die Information kryptografisch verschlüsselt werden. Die Frage ist, ob der in 2.5 angesprochene Header mitverschlüsselt werden sollte.

##### 3.1.1 Header verschlüsseln 
Da Kryptografie nicht in den Algorithmus integriert wird, muss der Header von außen gegeben werden, daher kann hier kein *fester*, vorgegebener Header verwendet werden. Der Verwender der Bibliothek müsste also selbst Maßnahmen zur Kennzeichnung ergreifen, sowie die Länge der zu entschlüsselnden Bytes angeben.

##### 3.1.2 Header nicht verschlüsseln
Wenn einem Angreifer Header, Algorithmus und Trägerbild bekannt sind, muss er zur Entschlüsselung der Informationen "nur" alle möglichen Seeds (Datentyp Long; 2<sup>64</sup> Möglichkeiten) durchgehen. Sobald er den korrekten Header auslesen kann, ist der Rest der Information auch in der richtigen Reihenfolge.

##### 3.1.3 Mögliche Lösung: Standard-Header nur optional
Man könnte dem Verwender der Bibliothek die Entscheidung überlassen, einen Standard-Header zu verwenden oder die benötigten Meta-Informationen selbst zu verwalten. Dies verkompliziert allerdings das Interface und muss daher durchdacht werden.

#### 3.2 Dateigröße (zu 4.3 und 4.4)
Trägerbilder werden durch die Verschlüsselung teilweise erheblich aufgebläht. Die Verschlüsselung von 10 Bytes kann eine Bilddatei von 1.279.547 Bytes (Original) auf 1.328.113 Bytes (verschlüsselt), also um 48.566 Bytes (3,8%) vergrößern. Bis jetzt auffällig (und auch logisch) ist, dass Fotos deutlich weniger aufgebläht werden als computergenerierte Bilder. 

Der Verlauf der Vergrößerung der Datei bei Verschlüsselung einer steigenden Anzahl von Bytes sollte untersucht werden. Außerdem sollten Gegenmaßnahmen gefunden werden, da die Dateigröße besonders im Hinblick auf soziale Netzwerke eine wichtige Rolle spielt.

### 4. Weiteres Vorgehen
#### 4.1 Bessere Integration in das Projekt / Tests
Der Algorithmus wurde unter Verwendung des vereinbarten Interfaces in das Projekt integriert. Die Implementierung ist jedoch noch sehr grob und nur zu Testzwecken geeignet. Es existieren kaum Unit-Tests und das Exception-Handling muss noch deutliche Verbesserungen erfahren. Außerdem könnten ein paar Anpassungen am Interface dessen Benutzung erheblich vereinfachen (z.B. die Verwendung von InputStreams statt Byte Arrays als Methodenparamter zur Übergabe der Trägerbilder und Nachrichten).

#### 4.2 Bilder unterschiedlicher Farbtiefen
Die aktuelle Implementation des Algorithmus arbeitet ausschließlich mit Farbtiefen von 24 und 32 Bit. Bilder mit anderen Farbtiefen werden von der Implementation aktuell abgelehnt. Hier muss sich also noch weiter mit der Repräsentation solcher Bilder in BufferedImage beschäftigt und die Entscheidung gefällt werden, sie zukünftig zu unterstützen oder weiterhin abzulehnen.

#### 4.3 Verbesserungen am Algorithmus
Auch nach Umsetzung von Lösungen der genannten Probleme (Abschnitt 3) sind noch diverse Verbesserungen am entwickelten Algorithmus denkbar, beispielsweise sollten einfarbige Flächen (besonders vollständig durchsichtige) nur an ihren Rändern manipuliert werden, um den Algorithmus gegenüber bestimmten optischen steganalytischen Verfahren robuster zu machen. Da dies rechnerisch einigermaßen aufwändig ist und die Kapazität der Bilder zur Aufnahme versteckter Informationen verringert, sollte darüber nachgedacht werden, solche Verbesserungen in der Bibliothek nur optional anzubieten.

#### 4.4 Algorithmus besser beschreiben
Die bisherige Beschreibung des Algorithmus ist lediglich ein Entwurf und enthält z.B. noch keine Kennziffern der Steganalyse. Die Beschreibung sollte also vervollständigt werden.

#### 4.5 Seeds (String vs. Long)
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

### GIF
GIF ist wie auch PNG ein verlustfreies Bildformat. Es kann Transparenz darstellen und Animationen erzeugen. Es kann 265 verschieden Farben darstellen(weniger als JPEG).

## Bisheriges Vorgehen
### JPEG
1. Ansatz
* Zuerst wurde versucht die Bytes direkt in das Codierte JPEG Format einzubeten. Dies war jedoch nicht möglich, da durch die Kodierung kleine         Änderungen zu großen Bildfehlern führen können oder zu einem Fehler beim Einlesen des JPEGs.
2. Least Significant Bit(LSB)
* Im weiteren Verlauf wurde das JPEG mit Javas **BufferedImage** decodiert und anschlißend das LSB der einzelnen Farbwerte verändert.
3. Henk-Algorithmus
* Das Bild wurde mit dem **BufferedImage** decodiert und die Farbwerte mit dem Henkalgorithmus verändert.

### GIF 
Ein einzelnes GIF lässt sich wie andere verlustfreie Datenformate (z.B. PNG) mithilfe von **BufferedImage** auslesen und steganographisch bearbeiten. 

Mit einem animierten GIF ist dies nicht möglich.
Animierte GIFs können mit einem Zerlege Algorithmus in ihre einzelnen Frames aufgespalten werden. Nun können diese mit den oberen Algorithmen bearbeitet werden und anschließend mit einem GIF Sequenzer wieder zusammengeführt werden.

Bisherige Implementierungen haben es möglich gemacht, dass Gif nach der Zerlegung ohne größere Bildfehler wieder zusammen zu führen. Bisher wurde noch nicht getestet ob aus diesen Gifs die Steganographischen Informationen herausgelesen werden können.

Für die Zerlegeung werden zwei Implementierungen genutzt. Die erste ist der Java ImageIO Reader. Dieser führt bei einigen GIFs zu einer IndexOutOfBounce Exception. In der zweiten Implementation wird daher die Klasse [GifDecoder](https://github.com/DhyanB/Open-Imaging) von Dhyan Blum für die Zerlegung benutzt.

## Probleme
### JPEG
Keine der genannten Ansätze kann für JPEG in der jetzigen Form umgesetzt werden. JPEG ist ein verlustbehaftetes Datenformat und daher können kleine Änderungen bei der encodierung verloren gehen.

## Weiteres Vorgehen
### JPEG
* JPEG kommt im Moment nicht als mögliches Datenformat in Frage
* Eventuell lässt sich das JPEG in ein verlustfreies JPEG umwandeln, alledings ist es sehr wahrscheinlich, dass es beim Hochladen auf eine Social Media Seite erneut verlustbehaftet komprimiert wird. Das kann bei Bedarf nochmal getestet werden.
* Einen De- und Encoder schreiben der die Quantisierung der versteckten Daten umgeht. Dies ist sehr aufwendig und erfordert viel wissen um die Kompressionsalgorithmen hinter JPEG.
* Möglich ist es jedoch, so gibt es z.B das Programm [jphide](https://github.com/h3xx/jphs) um Dateien in einer JPEG Datei zu verstecken.

### GIF
* Für die einzelnen steganografischen GIF Frames sind Tests nötig, außerdem muss getestet werden ob beim zusammensetzen der Frames die Informationen erhalten bleiben.

***

## MP3 (Richard Rudek)

### Allgemein

Ich habe mich die letzten Wochen mit dem Verstecken von Bytes in Audioformaten und speziell in MP3-Dateien beschäftigt. Dabei habe ich zwei Ansätze herausarbeiten können:

### Ansatz 1 - Nutzen der Java Audioklassen

In Java gibt es Klassen, die dazu dienen Audiodateien einzulesen und abzuspielen. Hierbei bestehen aber einige Probleme:
1.  Diese Klassen dienen nur zum Einlesen des Formats, der Frameanzahl, des Encodings und ähnlichem. Diese Informationen helfen leider nicht beim Verstecken von Nachrichten.
2. Es gibt zwar einen AudioFileReader und -Writer, diese sind aber abstrakt und müssen demnach selbst implementiert werden.
3. Die Javaklassen unterstützen von den bekannten Audioformaten nur die .wav-Dateien. Diese enthalten nur die "Rohdaten" für die Tonspur(en) und sind deshalb relativ groß.

Zusammenfassend kann ich also sagen, dass die Audioklassen in Java nur mehr Aufwand bedeuten, als wenn man einen eigenen Algorithmus schreibt. Deshalb habe ich diesen Ansatz verworfen.

### Ansatz 2 - Manuelle Bitänderung (mit MP3)

#### Idee:
Die Idee hierbei ist, dass von Datenbytes nur das letzte Bit (entsprechend der zu versteckenden Daten) geändert wird.
Da man die Datei direkt verändert, wird keine Kompression durchgeführt, wie es z.B. beim Konvertieren einer WAV- in eine MP3-Datei der Fall wäre. Somit ist die verlustbehaftete Kompression des MP3-Formats zumindest beim Verstecken und Herauslesen irrelevant. Trotzdem kann die Nachricht natürlich beim Hochladen in ein soziales Netzwerk verloren gehen.
Da man die Datei an sich nicht verändern möchte, dürfen keine essenziellen Bytes (z.B. Header) verändert werden. Der erste Schritt ist also das Finden der reinen Datenbytes.


#### Aufbau von MP3-Dateien:
Um die Datenbytes im MP3-Format zu finden, müssen wir uns den Aufbau der Datei angucken.
MP3-Dateien bestehen aus vielen Teilen, sogenannten Frames. Jeder dieser Frames ist per Definition für genau 0,026 Sekunden Spielzeit verantwortlich.
Ein Frame beginnt mit einem Header, der eine Länge von 32 Bit hat. Nach jedem Frameheader kann es eine Prüfsumme mit einer Länge von 16 Bit geben. Dies entscheidet sich am 16. Bit des Headers, sofern es gesetzt ist, folgt die Prüfsumme, andernfalls nicht.
Zusätzlich ist es möglich, dass am Anfang oder Ende der Datei, Metaddaten zu finden sind. Ob diese zu Beginn oder am Ende aufzufinden sind, hängt von der MP3-Version der Datei ab.

### Probleme

#### Herausforderungen bei MP3-Dateien:
Eine Herausforderung besteht nun beim Finden der einzelnen Frameheader, da diese nur anhand der elf führenden Einsen zu erkennen sind. Im Header selbst gibt es auch keinen Teil, der etwas zur Framelänge aussagt.
Außerdem kann es sein, dass die Datei mit Metadaten beginnt.

Man kann sich also weder darauf verlassen, dass die Datei mit einem Frameheader beginnt, noch kann man sich sicher sein, dass die ersten elf Einsen, die man findet, wirklich einen Header ankündigen (könnten Teil der Metadaten sein).

#### Lösung der Probleme:
Beide Probleme lassen sich lösen, wenn man sich Kandidaten für Header sucht und diese mit der MP3-Spezifikation abgleicht. Sollten alle Felder mit Werten besetzt sein, die dem Standard entsprechen, kann man sich sehr sicher sein, dass man den ersten Frameheader identifiziert hat.

##### Finden eines (des ersten) Headers:
gesucht ist: 11111111 111xxxxx xxxxxxxx xxxxxxxx
1. Man sucht also ein Byte, welches dem binären Wert 11111111 entspricht. Java nutzt das Zweierkomplement zur Darstellung von Bytes. Ein Byte, bei dem jedes Bit gesetzt ist, entspricht in Java also dem dezimalen Wert -1.
2. Wenn man eine -1 gefunden hat, holt man sich das folgende Byte und wandelt es in Bits um. Sind die ersten drei Bits gesetzt, hat man einen potentiellen Frameheader gefunden.

Ab dem zweiten Header wird das Verfahren etwas leichter, da man sich die Länge des Frames errechnen kann. Im Header gibt es zwar keine Framelänge, dafür aber eine Bitrate, die für diesen Frame konstant ist. Da jeder Frame 0,026 Sekunden lang ist, würde man z.B. bei einer Bitrate von 128 Kilobit pro Sekunde eine Länge von 416 Byte erwarten.

##### Beispielrechnung zur Framelänge:
- gegeben:
	- konstante Framezeit = 0.026 Sekunden = 26 Millisekunden
	- Bitrate = 128 Kilobit pro Sekunde = 128.000 Bit pro Sekunde = 128 Bit pro Millisekunde
- Rechnung:
	- 128 Bit pro Millisekunde * 26 Millisekunden = 3328 Bit
	- 3328 Bit / 8 = 416 Byte
- Ergebnis:
	- nach dem Frameheader, der eine Länge von 4 Byte (evtl. +2 Byte für die Prüfsumme) hat, folgen 416 Datenbytes

Man kann nun also mit der errechneten Bytezahl nach dem nächsten Header suchen.
Trotzdem sollte man diesen Header wieder analysieren, damit man sicher sein kann, dass der Frame valide ist. Außerdem findet man bei der Analyse heraus, unter welcher Bitrate der nächste Frame läuft, was beim Identifizieren des nächsten Header wichtig ist.

### Bisheriges Vorgehen

Zuerst habe ich ausprobiert, wie man die MP3-Dateien am besten manipulieren kann. Dazu habe ich Methoden geschrieben, die Bytes einlesen und diese in Bitdarstellung umzuwandeln. Nun ist es mir möglich enzelne Bits von Dateien zu ändern.
Mit Hilfe dieser Methoden habe ich es geschafft, Nachrichten in ein beliebiges Bytearray zu schreiben und herauszulesen. Prinzipiell lässt sich dieser Algorithmus auf jedes beliebige Bytearray anwenden (also nicht nur auf MP3).

### Weiteres Vorgehen

Geplant ist nun dem Dateiformat (vorerst nur von MP3) entsprechend, die Datenbytes zu finden und diese zu modifizieren. Dazu müssen bei MP3, wie schon beschrieben, die einzelnen Frames identifiziert werden.
Das Problem bei diesem Vorgehen ist, dass die Nachricht sequentiell versteckt wird. Um das zu unterbinden, kann man die Nachrichtenbits verteilen. Ein Algorithmus dazu wurde von Henk Lubig und mir entworfen. Dieser wird beim Verstecken in PNG-Bildern genutzt und ist dementsprechend von Herrn Lubig erklärt worden.
Zusätzlich ist noch geplant, den Algorithmus für weitere Audioformate zu realisieren (z.B. FLAC oder WAV).

***

## Video (Enrico de Chadarevian)

### Allgemein
#### Video Container
Um genau zu sein sollten wir erst über Video Containers sprechen, da Video Dateien wie z.B MP4 nicht nur aus Video bestehen, sondern häufiger aus einer Sammlung von Video, Audio und Text. 
Allgemein gesagt ein Video Container legt eine Datenstruktur fest um mehrere multimediale Inhalte zu speichern. Diese Struktur wir dann von so genannte codecs benutzt um z.B Video oder Audio Dateien zu lesen (decodieren) und schreiben (encodieren).

#### Video Formate
Es gibt eine Reihe von Video Formate die innerhalb eines Container benutzt werden können. Jedes Video Container legt fest welche Video formate unterstützt werden. 
Zum Beispiel innerhalb eines MP4 Container dürfen unteranderem diese Video Formate benutz werden:

1. HEVC/H.265 
2. MPEG-4
3. AVC/H.264

Die meisten Formate legen irgendwelche Methoden fest um Video Dateien zu komprimieren, da ohne Komprimierung diese sehr schnell zu sehr große Dateien führen würde.

Als ich über verschiedene Formate recherchiert habe, bin ich auf das Format H.264 gestoßen.

### Bisheriges Vorgehen
#### H.264
H.264 ist ein ziemlich interessantes Format, es benutzt unteranderem so genannte Motion Vectors um die Datenmenge zu reduzieren.
Einfach gesagt anstatt ein Video als eine Folge von Selbständige Frames zu definieren, werden hauptsachlich nach 3 Arten von Frames unterschieden:

- I-Frame (Intra-Frame)
- P-Frame (Predicted-Frame)
- B-Frame (Bidirectional-frame)

I-Frame entspricht einem Standbild. Es dient als Anker.
P-Frame benötigen Informationen von vorausgegangenen I-Frame oder P-Frame. 
B-Frame sind abhängig von vorausgegangenen und folgenden I-Frame oder P-Frame. 

Diese Informationen (die Bewegung zwischen Frames sozusagen) werden von Motion Vectors abgebildet. Damit kann man oft vermeiden, dass Teile eines Frames die sich zwischen zwei oder mehrere Frames nicht ändern, nicht mehrmals in mehrere Frames gespeichert werden.

Da P-Frames und B-Frames mehrere MVs beinhalten dachte ich mir diese nur so leicht zu andern das es kaum zu erkennen sein sollte, aber genug um damit Informationen zu einbedden.

Dafür müsste ich Folge schritte schaffen:

1. Video Demux (Video und Audio trennen, Audio wollen wir original halten)
2. Einzelne Frames auswerten (I-Frames, P-Frames und B-Frames trennen, I-Frames haben keine MVs)
3. MVs von P-Frames und B-Frames verändern (Einbedden von Informationen die wir verstecken wollen)
4. Video encodieren (Frames zu ein Video)
5. Video Remux (Video und Audio wieder zusammenfügen)

### Probleme
#### Java Codecs
Es gibt nicht viele libraries die in Java geschrieben sind, die es ermöglichen Video zu decodieren und encodieren.
Eigentlich nur eine "pure" Java library, [**Jcodec**](https://github.com/jcodec/jcodec). Grund dafür ist, durch Java ist es schwer die GPU zu bedienen dadurch sind „pure“ Java libraries sehr langsam um Video zu en- und decodieren (GPUs konnen im vergleich zu einer CPU oft Video deutlich schneller encodieren [link](https://www.linkedin.com/pulse/gpu-vs-cpu-encoding-part-1-bj%C3%B6rn-isakson)).

Alle andere libraries die ich finden konnte sind Wrapper libraries für FFmpeg (eine sehr mächtige in C geschriebene Bibliothek um Video zu Streamen, entpacken und verarbeiten).
Ich hab mich erst lange mit JCodec beschäftigt und bin so weit gekommen, dass ich MVs aus Frames auslesen und ändern konnte (Punkt 3). Jedoch hab ich es nicht geschafft die Frames wieder in ein Video zu encodieren. Leider ist diese library sehr schlecht dokumentiert und die community inaktiv. Nach mehrere Tagen von lesen des source code und Frustration. Hab ich mich entschieden ein anderes Weg zu probieren.

### Weiteres Vorgehen
#### FFmpeg
[FFmpeg](https://github.com/tanersener/mobile-ffmpeg) ermöglicht ziemlich einfach aus Video Dateien Bildern zu "extrahieren". Ich hab versucht diese als PNG Bildern zu speichern und durchs ["Henk-Algorithmus"](#bild-steganografie) Informationen zu verstecken und es hat funktioniert! Problem war jetzt die Stenographische Bilder wieder so zu ein Video encodieren, dass diese auch verlustfrei später wieder decodiert werden könnten. Nach mehreren Versuchen bin ich aufs FFV1 codec gestoßen, dieses codec ist komplett verlustfrei. 
Die originale Bildern nach encodierung und decodierung sind Pixel-Identisch und die versteckten Informationen bleiben auch erhalten! FFV1 encodierte Videos kann man in ein AVI Container speichern.
Was ich jetzt noch zu machen habe:
-	Bis jetzt habe ich nur dieses manuell durch FFmpeg geschafft, ich muss ein Programm schreiben, was dieses programmatisch machen kann.
-	„Henk-Algorithmus“ so implementieren, dass nicht nur ein Bild benutzt wird um die Daten zu verstecken, sondern diese auf mehreren Bildern verteilt.
-	Theoretisch sollte dieses auch auf Android portierbar sein, muss dieses aber noch testen.
-	Interface implementieren


