(Alles was mit "//" steht sind Kommentare
1. [Allgemein](#allgemein)
2. [Depedencys](#dependencies)
2. [Installation](#installation)


# Allgemein

## Einleitung
Diese Bibliothek bietet dem Nutzer die Möglichkeit verschiedene Datenformate steganographisch zu bearbeiten und auf verschiedenen Social Media Seiten hochzuladen und herunterzuladen.

### Steganographie
Steganographie beschreibt den Vorgang, Daten in einer Datei (Bild, Video, Text etc.) zu verstecken ohne das die Datei auffällig verändert wird. Diese Bibliothek bietet die Möglichkeit des Enkodierens von Bytes in eine Datei und das Dekodieren dieser Datei um die versteckten Bytes wieder auszulesen.

### Social Media Dienste
Um diese steganographisch bearbeiteten Dateien zugänglich zu machen, bietet es sich an, diese über soziale Netzwerke zu teilen. Die Bibliothek integriert die Möglichkeit, die steganographisch bearbeiteten Bilder unter einem bestimmten Kennwort hochzuladen und über eben dieses Kennwort die Daten auch wieder herunterzuladen. 


# Dependencies
[FFmpeg](https://ffmpeg.org/) und FFprobe werden im Hintergrund benutzt um Videos zu dekodieren und enkodieren. Eine vor-kompiliere Version der zwei Programme ist im Projekt vorgegeben (für Windows und Linux). 
Falls eine andere Distribution oder eine neue Version von FFmpeg oder FFprobe benutzt sein soll, kann dieses wie folgt gemacht werden:

1. FFmpeg oder FFprobe (oder beide) in einem Ordner kopieren
2. Path zum neuen Order [hier](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html#setFfmpegBin(java.io.File)) setzen.

# Installation
## Repository
1. Klonen des Github repositorys
2. Repository als Maven Projekt öffnen
3. mvn dependencys installieren
4. mvn clean package durchführen
5. die erzuegte jar in das Projekt einbinden
   1. Terminal: `install:install-file -Dfile=<path-to-jar> -DgroupId=htw.ai.projektstudium -DartifactId=steganography -Dversion=0.0.1-SNAPSHOT -Dpackaging=jar -DgeneratePom=true `
   2. In die POM: 
      ```xml
        <dependency>
            <groupId>htw.ai.projektstudium</groupId>
            <artifactId>steganography</artifactId>
            <version>0.0.1-SNAPSHOT</version>
        </dependency>

## ZIP-Ordner
1. Herunterladen des Release ZIP-Ordners
2. ZIP-Ordner entpacken
3. JAR file in Projekt einbauen z.B. mit Maven

### AVI (CorePNG)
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