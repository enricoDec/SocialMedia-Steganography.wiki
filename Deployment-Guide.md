(Alles was mit "//" steht sind Kommentare
1. [Allgemein](#allgemein)
   1. [Einleitung](#einleitung)
   2. [Umfang](#umfang)
2. [Depedencys](#dependencies)
2. [Installation](#installation)
3. [Nutzung](#nutzung) //Hier könnten Informationen zu nicht umsetzbaren Funktionen sein
   1. [Main](#main)
   2. [Datenformate](#datenformate)
      1. [ImageSteg](#imagesteg)
      2. [Animated GIF](#animated-gif)
      3. [MP3](#mp3)
      4. [AVI](#avi-corepng)
   3. [Api's](#apis)
      1. [Imgur](#imgur)
      2. [Reddit](#reddit)
      3. [Tumblr](#tumblr)
      4. [Twitter](#twitter)
4. [Erweiterung](#erweiterung) //oder hier

# Allgemein

## Einleitung
Diese Bibliothek bietet dem Nutzer die Möglichkeit verschiedene Datenformate steganographisch zu bearbeiten und auf verschiedenen Social Media Seiten hochzuladen und herunterzuladen.

### Steganographie
Steganographie beschreibt den Vorgang, Daten in einer Datei (Bild, Video, Text etc.) zu verstecken ohne das die Datei auffällig verändert wird. Diese Bibliothek bietet die Möglichkeit des Enkodierens von Bytes in eine Datei und das Dekodieren dieser Datei um die versteckten Bytes wieder auszulesen.

### Social Media Dienste
Um diese steganographisch bearbeiteten Dateien zugänglich zu machen, bietet es sich an, diese über soziale Netzwerke zu teilen. Die Bibliothek integriert die Möglichkeit, die steganographisch bearbeiteten Bilder unter einem bestimmten Kennwort hochzuladen und über eben dieses Kennwort die Daten auch wieder herunterzuladen. 

## Umfang

### Datenformate
Die Bibliothek unterstützt die steganographische Bearbeitung von (Enkodieren und Dekodieren):
* PNG
* BMP
* GIF
* AVI
* MP3

Zusätzlich lassen sich Einstellungen zur Verschlüsselung angeben. Es ist möglich, bei der Enkodierung einen **seed** festzulegen, um eine stärkere Verschlüsselung zu ermöglichen. Dieser muss dann auch bei der Dekodierung angegeben werden.

### APIs
Über verschiedene APIs kommuniziert die Bibliothek mit sozialen Netzwerken. Diese Bibliothek unterstüzt:
* Reddit (Nur PNG (GIF))
* Imgur (Nur PNG, GIF)
* Tumbler (PNG, MP3)

Es ist möglich, sich das erzuegte steganographische Bild zu speichern und seperat hochzuladen, jedoch gibt es keine Garantie, dass das Bild wieder entschlüsselt werden kann. Dies unterscheidet sich von Social Media zu Social Media sehr stark. In der Sektion [Erweiterung](#erweiterung) werden einige Netzwerke genannt, für die keine Umsetzung möglich war.

# Dependencies
[FFmpeg](https://ffmpeg.org/) und FFprobe werden im Hintergrund benutzt um Videos zu dekodieren und enkodieren. Eine vor-kompiliere Version der zwei Programme ist im Projekt vorgegeben (für Windows und Linux). 
Falls eine andere Distribution oder eine neue Version von FFmpeg oder FFprobe benutzt sein soll, kann dieses wie folgt gemacht werden:

1. FFmpeg oder FFprobe (oder beide) in einem Ordner kopieren
2. Path zum neuen Order [hier](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html#setFfmpegBin(java.io.File)) setzen.

# Installation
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
# Nutzung
## Main
// Beschreibung Nutzung des Hauptinterface
## Datenformate
### ImageSteg 
//PNG, BMP Steganographie
### Animated GIF 
Animierte GIF lassen sich über die Klasse **AnimatedGIF** steganographisch bearbeiten.
```java
//Variables
byte[] payload = "HelloWorld".toBytes() // Message to hide
byte[] animatedGif = Files.readAllBytes(file.toPath()); //Load gif from file

//Encode 
AnimatedGif gifUtil = new AnimatedGif();
byte[] hiddenAnimatedGIF = steganography.encode(animatedGif, payload);

// use of a seed
int seed = 123456789;
byte[] seededAnimatedGIF = steganography.encode(animatedGif, payload, seed)

-----------------------------------

// Decode
byte[] payload = steganographie.decode(hiddenAnimatedGif);
// decoding with a seed
int seed = 123456789; // has to be the same as encoding
byte[] seededAnimatedGIF = steganography.decode(hiddenAnimatedGif, seed)
 ```
### MP3 
// MP3Steganography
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
// hier könnten noch Infos zu JPEG, TIFF, MP4 hinkommen
## APIs
### Imgur
### Reddit
### Tumblr
### Twitter
// hier könnte noch was zu Youtube, Instagramm, etc. hinkommen
# Erweiterung
// Erläuterung der Schnittstellen
// Hier soll gezeigt werden wie die Bibliothek erweitert werden kann und / oder
was nicht zmgesetzt werden konnte MP4, YouTube, JPEG etc.
## Datenformate
Für das hinzufügen von weiteren Datenformaten (z.B. JPEG) steht das Interface `Steganographie` zur verfügung. für dieses müssen die folgenden Methoden implementiert werden:
```java
   byte[] encode(byte[] carrier, byte[] payload, long seed)
   byte[] decode(byte[] steganographicData, long seed)
   boolean isSteganographicData(byte[] data, long seed)
```
## JPEG
Eine steganographische Bearbeitung von JPEGs ist möglich, wurde aber im Rahmen des Projektes nicht umgesetzt. JPEG ist ein verlustbehaftetes Datenformat, wodurch beim encodieren des Bildes Daten verloren gehen können. Daher eignete sich das Datenformat nicht für eine byteorientierte Veränderung des decodierten Bildes.
