#Erweiterung

## AVI (CorePNG)
Momentan wird für das dekodieren und enkodieren der Videos ffmpeg benutzt. 
Ffmpeg ist eine Konsolenanwendung die intern benutzt wird, dieses wird durch ein [wrapper](https://github.com/kokorin/Jaffree) kontrolliert. Durch TCP Sockets wird die Ausgabe aus FFmpeg ausgelesen und von der JVM eingelesen. Dies ist keine optimale Lösung da ffmpeg nicht plattformunabhängig ist.

Es wurde aber entkoppelt implementiert, damit man in der Zukunft selbst ein Encoder und Decoder implementieren kann.
Dafür muss man die zwei Interfaces [IDecoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IDecoder.html) und [IEncoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IEncoder.html) implementieren und die Klasse [VideoSteg](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html) anpassen.

## Twitter