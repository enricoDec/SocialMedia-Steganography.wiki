# Nutzen
1. [Implementierte Funktionen](#Implementierte-Funktionen)
   1. [Video](#Video-Steganographie)

2. [Unterstützte Formate](#Unterstützte-Formate)
3. [Unterstützte API's](#unterstützte-apis)
   1. [Reddit](#reddit)
   2. [Imgur](#imgur)
4. [Mögliche Funktionen](#Mögliche-Funktionen)
5. [Social media API's](#Social-media-APIs)
   1. [Beispiel](#name-der-api-vorname-nachname)
6. [Datenformate](#Datenformate)
   1. [Beispiel](#datenformat-vorname-nachname)
   2. [Video](#video-enrico-gamil-toros-de-chadarevian)

## Implementierte Funktionen:
### Video Steganographie
- Decodieren eines Video zu Buffered Images (Unterstützte Formate [hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders))
- Verteilung der Encodierung des Payload in decodierte Buffered Images
- Encodierung des Payload durchs "Henk-Algorithmus"
- Encodierung der Encodierte Buffered Images zum Video (Es wird immer zum .avi, benutztes Codec ist png)
- Decodierung eines Encodiertes Video
- Demuxing von Audio und Remuxing (Audio wird im Steganographischen Video original gehalten)
- Multi-threading zum Decodieren
- Multi-threading zum Encodieren
- In-Memory Encodierung und Decodierung
- Debug Option zum debuggen
- Unit und Integration Tests

Das Erstellen von Klassen mit welchen man Datenformate steganographisch bearbeiten kann.
Dazu gehört das **encodieren**, mit welchem man ein Video und eine zu verschlüsselnde Payload übergibt. Anschließend wird die Payload im Video versteckt und dieses bearbeitete zurückgegeben.

```java
        //CARRIER
        File carrier = new File("PATH_TO_CARRIER");
        //PAYLOADS
        File payload = new File("PATH_TO_PAYLOAD");

        VideoSteg videoSteg = new VideoSteg();

        //CONFIG
        //Optional but suggested
        ImageIO.setUseCache(false);
        videoSteg.setDebug(true);
        //Can be omitted (Default is Single-threaded) 
        //When Encoding both DecodingThreads and EncodingThreads are used (Video is Decoded to Buffered Images)
        videoSteg.setMaxDecodingThreads(MAX_NUMBER_OF_THREADS_TO_DECODE);
        videoSteg.setMaxEncodingThreads(MAX_NUMBER_OF_THREADS_TO_ENCODE);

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

Über das **Decodieren** können die im Video versteckten Informationen wieder herausgelesen werden. Der User erhält die versteckte Payload zurück.

```java
        VideoSteg videoSteg = new VideoSteg();

        //CONFIG
        //Optional but suggested
        ImageIO.setUseCache(false);
        videoSteg.setDebug(true);
        //Can be omitted (Default is Single-threaded) 
        videoSteg.setMaxDecodingThreads(MAX_NUMBER_OF_THREADS_TO_DECODE);

        //DECODE
        File stegVideo = new File("PATH_TO_SAVE_LOCATION/Steg-Video.avi");
        byte[] secret;
        //Option 1: If Default Seed used to Encode
        secret = videoSteg.decode(Files.readAllBytes(stegVideo.toPath()));
        //Option 2: If Custom Seed used to Encode
        secret = videoSteg.decode(Files.readAllBytes(stegVideo.toPath()));
        secret = videoSteg.decode(ByteArrayUtils.read(stegVideo), CUSTOM_SEED_L);

        //Save Output
        FileOutputStream secretOutput = new FileOutputStream(new File("SAVE_LOCATION/PAYLOAD.FORMAT"));
        secretOutput.write(secret);
        
        secretOutput.close();
```

### Unterstützte Formate:
**Bildformate:**
* PNG, GIF, TIFF, BMP, ...

**Videoformate:**
* Input Carrier darf alle [hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders) gelistete Formate haben
* Output ist immer .AVI

**Audioformate:**
* MP3,...

Die Interaktion mit verschieden Social Media Platformen ist über die Bibliothek ist möglich. Dies beinhaltet das **Anmelden**, **Hochladen** und **Herunterladen** von Inhalten, sowie das Subsciben zu einem Service der in regelmäßigen Abständen Daten zu einem bestimmten Keyword downloaded.

`Code Beispiel`

### Unterstützte API's
#### Name der API:
* Was ist damit möglich?
* Für welche Datenformate wurde getestet?
 
_Ein Beispiel das ich mal geschrieben hatte_
#### Reddit:
Das **Anmelden** bei Reddit funktioniert über eine automatische? Tokengenerierung mit Outh2.

Mit Reddit ist es möglich Steganograhische Daten **hochzuladen** und auch wieder **herunterzuladen**. Bisher funktionierte der Upload eines PNGs der mit dem Henk-Algorithmus steganographisch bearbeitet wurde. Nach dem Herunterladen konnten die Daten über den Algorithmus entnommen werden.

Das **Subscriben** zu einem zu einem Subreddit ist ebenfalls möglich und kann bis zu 30 Anfragen pro Minute umsetzen.

`Code Beispiel`
#### Imgur:
Ebenso wie bei Reddit läuft die **Anmeldung** über OAuth2.
`Code Beispiel`



## Mögliche Funktionen:
### Überschrift
* Was wird noch umgesetzt?
## Nicht möglich:
### Überschrift
* Alles was verworfen wurde und warum

### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 

# Social media API's
## Name der API (Vorname Nachname)
### Allgemein
Informationen zur API:
* Was ist es für eine Social Media?
* Bietet der Dienst eine API an?
* Welche API's wurden genutzt?
### Funktionen
* Anmelden
* Posten
* Suchen
* Downloaden
### Probleme
* Welche Funktionen waren schwierig umzusetzen und warum?
* Was funktioniert nicht und warum?
* Welche Ansätze wurden verworfen?
* Welche Probleme konnten gelöst werden

### Weiteres Vorgehen
* Was muss noch getan werden zu Vervollständigung?
# Datenformate
## Datenformat (Vorname Nachname)
### Allgemein
* Informationen zum Datenformat.
* Besonderheiten
### Bisheriges Vorgehen
* Ideen
* Was wurde bisher ausprobiert / Ansätze
* Bisheriger Ablauf
### Probleme
* Wo treten Probleme auf?
* Gibt es Lösung für die Probleme?
### Weiteres Vorgehen
* Was muss zur Vollendung getan werden?

## Video (Enrico Gamil Toros de Chadarevian)
### Allgemein
Enkodierung schritte Übersicht:
* Video -> Frames
* Frames -> Pictures
* Pictures -> Henk Algo
* Encoded Pictures -> Video

Dekodierung schritte Übersicht:
* Video -> Frames
* Frames -> Pictures
* Pictures -> Henk Algo

#### Enkodierung
Ein Video wird ausgelesen und als byte[] interpretiert. Durch FFmpeg wird das Video zu unterschiedliche Streams dekodiert, alle Streams außer Video und Audio streams wergen ignoriert. Audio Stream wird als temporäre Datei gespeichert. 
Ein so genanntes Frame consumer liest aus dem Video Stream die einzelne Frames aus und konvertiert jede zu einem Buffered Image. Die Bilder werden dann durchs "Henk-Algorithmus" enkodiert. Die enkodierte Bilder und das originale Audio stream werden dann durchs Video Encoder wieder zu einem Video enkodiert.

### Dekodierung
Steganographisches Video wird ausgelesen und als byte[] interpretiert und wie bei der Enkodierung dekodiert. Die einzelnen Bilder werden dann durchs „Henk-Algorithmus“ dekodiert. Alle bytes die dekodierte werden, werden zusammen gefugt und voilà.

### Probleme
* .AVI wird von meisten Social medias re-enkodiert zu .mp4 mit h266 codec (Mehr als 80% verlust der enkodierte Informationen)

* Video auf Could-Platform hochladen und link auf Social Medias posten
* Encoder und Alghoritmus implementieren, der mit h266 ungehen kann
### TODO
* JSON Config datei zur Configuration (Pfad zu FFmpeg, multithreading etc..)
* Logger
* Progress Subscription 