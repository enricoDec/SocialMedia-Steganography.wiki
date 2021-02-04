#Erweiterung

## AVI (CorePNG)
Momentan wird für das de- und enkodieren der Videos ffmped benuzt. 
Ffmpeg ist eine Konsolenanwendung die intern benuzt wird, dieses wird durch ein [wrapper](https://github.com/kokorin/Jaffree) kontrollier. Durch TCP Sockets wird die Ausgabe aus FFmpeg ausgelesen und von der JVM eingelesen. Dies ist keine optimale lösung da ffmpeg nicht platformunabhangig ist.

Es wurde aber entkoppelt implementiert, damit man in der Zukunft selbst ein enkoder und decoder implementieren kann.
Dafür muss man die zwei Interfaces [IDecoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IDecoder.html) und [IEncoder](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/encoders/IEncoder.html) implementieren und die classe [VideoSteg](https://enricodec.github.io/ProjektStudiumSteganography/steganography/video/VideoSteg.html) anpassen.

## Twitter