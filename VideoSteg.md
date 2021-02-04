# Steganografie in Video-Dateien

## Beschreibung des Algorithmus

## Unterstützte Formate
| Format | Algorithmus                  | Ausgabe |
|--------|------------------------------|---------|
| AVI    | Henk-Algorithmus (RandomLSB) | AVI     |
| MP4    | Henk-Algorithmus (RandomLSB) | AVI     |
| MPEG   | Henk-Algorithmus (RandomLSB) | AVI     |

[Hier](https://ffmpeg.org/ffmpeg-codecs.html#Video-Decoders) sind alle unterstützte Formate aufgelistet.   
**Resultat des enkodieren wird immer AVI sein.**
## Code-Beispiele VideoSteg

Mochte man ein Video direkt enkodieren oder dekodieren ohne dieses auf eine Social Media zu posten, kann dieses wie folgt gemacht werden:

**Config**

Als Erstes sollte man die hier erwähnte Einstellungen vornehmen, ist aber nicht erforderlich.
```java
//CONFIG
//Optional but suggested
ImageIO.setUseCache(false);
videoSteg.setDebug(true);
//Default is Single-threaded
//When Encoding both DecodingThreads and EncodingThreads are used (Video is Decoded to Buffered Images to be than encoded with payload)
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
//Option 1: If Default Seed used to Encode
secret = videoSteg.decode(Files.readAllBytes(stegVideo.toPath()));
//Option 2: If Custom Seed used to Encode
secret = videoSteg.decode(ByteArrayUtils.read(stegVideo), CUSTOM_SEED_L);

//Save Output
FileOutputStream secretOutput = new FileOutputStream(new File("SAVE_LOCATION/PAYLOAD.FORMAT"));
secretOutput.write(secret);
secretOutput.close();
```