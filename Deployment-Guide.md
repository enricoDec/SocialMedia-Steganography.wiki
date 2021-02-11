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
2. Pfad zum neuen Order durch Aufruf [dieser](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html#setFfmpegBin(java.io.File)) Methode setzen.

# Installation
## Repository
1. Klonen des Github-Repositorys
2. Repository als Maven-Projekt öffnen
3. mvn dependencys installieren
4. mvn clean package durchführen
5. Die erzeugte jar in das Projekt einbinden
   1. Terminal: `install:install-file -Dfile=<path-to-jar> -DgroupId=htw.ai.projektstudium -DartifactId=steganography -Dversion=0.0.1-SNAPSHOT -Dpackaging=jar -DgeneratePom=true `
   2. In die POM: 
      ```xml
        <dependency>
            <groupId>htw.ai.projektstudium</groupId>
            <artifactId>steganography</artifactId>
            <version>0.0.1-SNAPSHOT</version>
        </dependency>

## ZIP-Ordner
1. Herunterladen des Release-ZIP-Ordners
2. ZIP-Ordner entpacken
3. JAR-Datei in Projekt einbauen z.B. mit Maven