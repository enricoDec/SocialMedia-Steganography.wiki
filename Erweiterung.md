## AVI (CorePNG)
Momentan wird für das dekodieren und enkodieren der Videos ffmpeg benutzt. 
Ffmpeg ist eine Konsolenanwendung die intern benutzt wird, dieses wird durch ein [wrapper](https://github.com/kokorin/Jaffree) kontrolliert. Durch TCP Sockets wird die Ausgabe aus FFmpeg ausgelesen und von der JVM eingelesen. Dies ist keine optimale Lösung da ffmpeg nicht plattformunabhängig ist.

Es wurde aber entkoppelt implementiert, damit man in der Zukunft selbst ein Encoder und Decoder implementieren kann.
Dafür muss man die zwei Interfaces [IDecoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IDecoder.html) und [IEncoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IEncoder.html) implementieren und die Klasse [VideoSteg](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html) anpassen.

## Twitter
Für die Twitter API wurde die Bibliothek Twitter4J benutzt. Das Authentifizieren wurde mit OAuth ermöglicht. Dadurch konnten Bildformate wie JPEG auf Twitter gepostet werden, jedoch war JPEG für das steganographische Verschlüsseln nicht kompatibel. Andere Formate wie PNG wurden von Twitter so stark komprimiert, dass die RGB-Werte der Bilder sich verändert haben und das Bild nicht mehr zu erkennen war. Der Grund für die starke Komprimierung war nicht auffindbar. 

## JPEG
JPEG ist ein verlusbelastetes Datenformart mit einem starken Kompressionsalgorithmus. Der grad des Verlustes lässt sich bei der Kompression Parametrisieren (Qualitätsfaktor 1 = hoher Verlsut, Qualitätsfaktor 10 = niedriger Verlust)

**Die JPEG Kompression findet in fünf Schritten statt:**
1. Transformation aus RGB in einen geeigneten Farbraum(optional, verlustfrei)
2. Chroma Subsampling(verlustfrei)
3. Anwendung diskreter Cosinus Transformation(verlustfrei)
4. Quantisierung(verlust)
5. Entropiekodierung(verlustfrei)

### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 
Alle Dienste die nur JPEG zulassen sind daher nicht mit dieser Bibliothek nutzbar.