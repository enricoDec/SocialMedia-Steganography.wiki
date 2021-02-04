# Steganografie in Video-Dateien

## Beschreibung des Algorithmus
Damit man Nachrichten in einer Video Datei verstecken kann, steht die Klasse [VideoSteg](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html) zur Verfügung.

Els erstes wird beim de- und enkodieren ein objekt der Klasse [Video](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/Video.html) instanziert. Diese Klasse liest durch ffprobe alle notwendige informationen aus dem byte array des Video und speichert diese als attribute des Objekt Video. 

**Enkodieren**   
Mittels FFmpeg wird das Video zu unterschiedliche Streams dekodiert, alle Streams außer Video und Audio streams werden ignoriert. Audio Stream wird als temporäre Datei gespeichert.

Ein so genanntes Frame consumer liest aus dem Video Stream die einzelnen Frames aus (decoding) und konvertiert diese zu BufferedImage. Die einzelne Bilder werden dann durch den "Henk-Algorithmus" enkodiert. Die enkodierten Bilder und das originale Audio stream werden dann durch den Video Encoder wieder zu einem Video enkodiert. Zum Enkodieren wird immer das CorePNG codec benutzt, also das entstandene Steganographic Video wird immer AVI als format haben.

**Dekodieren**   
Steganographisches Video wird ausgelesen und als byte[] interpretiert und wie bei der Enkodierung dekodiert. Die einzelnen Bilder werden dann durchs „Henk-Algorithmus“ dekodiert. Alle bytes die dekodierte werden, werden zusammen gefugt.

## Unterstützte Formate
| Format | Algorithmus                  | Ausgabe |
|--------|------------------------------|---------|
| AVI    | Henk-Algorithmus (RandomLSB) | AVI     |
| MP4    | Henk-Algorithmus (RandomLSB) | AVI     |
| MPEG   | Henk-Algorithmus (RandomLSB) | AVI     |

[Hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders) sind alle unterstützte Formate aufgelistet.   
**Resultat des enkodieren wird immer AVI sein.**

## Verwendung der Klasse VideoSteg

### Configuration
Da das de- und enkodieren von Videos eine sehr Resourcen auffendige aufgabe sein kann, wurde eine multi-Threaded variante von [encode](https://github.com/enricoDec/ProjektStudiumSteganography/blob/773c4f80cd30329b7d56ce75dacbca6c084fb3d6/src/main/java/steganography/video/VideoSteg.java#L139) und [decode](https://github.com/enricoDec/ProjektStudiumSteganography/blob/773c4f80cd30329b7d56ce75dacbca6c084fb3d6/src/main/java/steganography/video/VideoSteg.java#L247) implementiert. 
Standardmäßig wird die Single-Threaded variante benutzt, man kann aber die multi-Threaded variante benuzten durch das setzen der nummer von Threads die beim enkodiren und dekodieren benutzt sein sollten.
```java
VideoSteg videoSteg = new VideoSteg();
videoSteg.setMaxDecodingThreads(MAX_NUMBER_OF_THREADS_TO_DECODE);
videoSteg.setMaxEncodingThreads(MAX_NUMBER_OF_THREADS_TO_ENCODE);
```
Es wird nie gleichzeitig enkodiert und dekodiert, wurde aber separat gehalten um mehr kontrolle am Nutzter zu geben. Man sollte aber beachten, dass zum Beispiel beim auffruf von der methode encode() erst das Video dekodiert wird (zu einzelene Frames) dann enkodiert.

Es gibt auch die möglichkeit ausgaben auf der konsole hiermit einzuschalten:
```java
VideoSteg videoSteg = new VideoSteg();
videoSteg.setDebug(true);
```

## Code-Beispiele VideoSteg (Enkodieren und Dekodieren)

Mochte man ein Video direkt enkodieren oder dekodieren ohne dieses auf eine Social Media zu posten, kann dieses wie folgt gemacht werden:

**Config**

Als Erstes sollte man die hier erwähnte Einstellungen vornehmen, ist aber nicht erforderlich.
```java
//CONFIG
//Optional but suggested
ImageIO.setUseCache(false);
videoSteg.setDebug(true);
//Default is Single-threaded
//When Encoding both DecodingThreads and EncodingThreads are used 
//
***
(Video is Decoded to Buffered Images to be than encoded with payload)
videoSteg.setMaxDecodingThreads(MAX_NUMBER_OF_THREADS_TO_DECODE);
videoSteg.setMaxEncodingThreads(MAX_NUMBER_OF_THREADS_TO_ENCODE);
```
**Encode**  
- *Carrier* (Video)
- *Payload* (Geheime Nachricht)
```java
//CARRIER
File carrier = new File("PATH_TO_CARRIER");
//PAYLOAD
File payload = new File("PATH_TO_PAYLOAD");

VideoSteg videoSteg = new VideoSteg();
// Config hier einfügen 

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
- *stegVideo* (Enkodiertes Video)
```java
File stegVideo = new File("PATH_TO_SAVE_LOCATION/Steg-Video.avi");

//DECODE
byte[] secret;
VideoSteg videoSteg = new VideoSteg();
// Config hier einfügen 

//Option 1: If Default Seed used to Encode
secret = videoSteg.decode(Files.readAllBytes(stegVideo.toPath()));
//Option 2: If Custom Seed used to Encode
secret = videoSteg.decode(ByteArrayUtils.read(stegVideo), CUSTOM_SEED_L);

//Save Output
FileOutputStream secretOutput = new FileOutputStream(new File("SAVE_LOCATION/PAYLOAD.FORMAT"));
secretOutput.write(secret);
secretOutput.close();
```