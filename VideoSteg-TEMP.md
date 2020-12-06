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
- Encodierung der Encodierte Buffered Images zum Video (Es wird immer zum .avi)
- Decodierung eines Encodiertes Video
- Demuxing von Audio und Remuxing (Audio wird im Steganographischen Video original gehalten)
- Multi-threading zum Decodieren implementiert
- Multi-threading zum Encodieren implementiert
- In-Memory Encodierung und Decodierung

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
* Output ist immer .AVI (codec ...)

**Audioformate:**
* MP3,...

....

## Mögliche Funktionen:
### Überschrift
* Was wird noch umgesetzt?
## Nicht möglich:
### Überschrift
* Alles was verworfen wurde und warum

### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 

### MP4 H264
Da alle Informationen aller Frames zu speichern sehr schnell zu einer riesigen Datenmenge führen würde, versuchen die meisten codecs diese  irgendwie zu reduzieren. Das heißt auch die meisten Video Formate sind verlustbehaftet.
Die Idee war aber ein H264 codiertes Video direkt zu decodieren und encodieren, ohne erst das Video zu einzelne Bildern zu konvertieren, um zu vermeiden, dass das Payload in irgendeiner Stelle geschrieben wird die vielleicht später komprimiert wird. 
Eine mögliche Lösung dafür ist das Payload mittels Manipulation der MVs des Video zu enkodieren.
Dafür braucht man ein tool was MVs eines Video auslesen, manipulieren und schreiben kann. 
Möglichkeit 1, man schreibt dieses tool selbst, dass heißt ein de- und Encoder selbst zu implementieren und das für jedes codec was man unterstützen will. Möglich, aber eine sehr Große Aufgabe. 
Zweite Variante ein schon existierenden zu benutzten. Ich konnte aber nicht viele libraries die in Java geschrieben sind finden, die es ermöglichen Video zu decodieren und encodieren. Eigentlich nur eine "pure" Java library, [**Jcodec**](https://github.com/jcodec/jcodec) (sehr schlecht dokumentiert). Grund dafür ist wahrscheinlich, dass Videoverarbeitung sehr platformabhängig ist und platformabhängigkeit in Java ist schwer zu programmieren und macht wenig sinn. Ein weiteres Grund ist, um Video zu en- und dekodieren muss man viel mit Arbeitsspeicher arbeiten, was ja in Java kaum direkt einflussbar ist.


...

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
Ein so genanntes Frame consumer liest aus dem Video Stream die einzelnen Framen aus und konvertiert jede zu einem Buffered Image. Die Bilder werden dann durchs "Henk-Algorithmus" enkodiert. Die enkodierten Bilder und das originale Audio stream werden dann durchs Video Encoder wieder zu einem Video enkodiert.

### Dekodierung
Steganographisches Video wird ausgelesen und als byte[] interpretiert und wie bei der Enkodierung dekodiert. Die einzelnen Bilder werden dann durchs „Henk-Algorithmus“ dekodiert. Alle bytes die dekodierte werden, werden zusammen gefugt und voilà.

### Probleme
* .AVI wird von meisten Social medias re-enkodiert zu .mp4 mit h266 codec (Mehr als 80% verlust der enkodierte Informationen)

* Video auf Could-Platform hochladen und link auf Social Medias posten
* Encoder und Algorithmus implementieren, der direkt mit h266 umgehen kann
### TODO
* JSON Config datei zur Konfiguration (Pfad zu FFmpeg, multithreading etc..)
* Logger
* Progress Subscription 