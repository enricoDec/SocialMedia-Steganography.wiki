# Steganografie - Zwischenbericht - Stand 11.11.2020 (Richard Rudek, Verstecken in Audio- bzw. MP3-Dateien)

Ich habe mich die letzten Wochen mit dem Verstecken von Bytes in Audioformaten und speziell in MP3-Dateien beschäftigt. Dabei habe ich zwei Ansätze herausarbeiten können:

## Ansatz 1 - Nutzen der Java Audioklassen

In Java gibt es Klassen, die dazu dienen Audiodateien einzulesen und abzuspielen. Hierbei bestehen aber einige Probleme:
1.  Diese Klassen dienen nur zum Einlesen des Formats, der Frameanzahl, des Encodings und ähnlichem. Diese Informationen helfen leider nicht beim Verstecken von Nachrichten.
2. Es gibt zwar einen AudioFileReader und -Writer, diese sind aber abstrakt und müssen demnach selbst implementiert werden.
3. Die Javaklassen unterstützen von den bekannten Audioformaten nur die .wav-Dateien. Diese enthalten nur die "Rohdaten" für die Tonspur(en) und sind deshalb relativ groß.

Zusammenfassend kann ich also sagen, dass die Audioklassen in Java nur mehr Aufwand bedeuten, als wenn man einen eigenen Algorithmus schreibt. Deshalb habe ich diesen Ansatz verworfen.

## Ansatz 2 - Manuelle Bitänderung

### Idee:
Die Idee hierbei ist, dass von Datenbytes nur das letzte Bit (entsprechend der zu versteckenden Daten) geändert wird. Dazu muss man logischerweise herausfinden, wie die Audiodateien aufgebaut sind, damit man die Datenbytes überhaupt finden kann.
Da man die Datei direkt verändert, wird keine Kompression durchgeführt, wie es z.B. beim Konvertieren einer WAV- in eine MP3-Datei der Fall wäre. Somit ist die verlustbehaftete Kompression des MP3-Formats irrelevant.

### Aufbau von MP3-Dateien:
MP3-Dateien bestehen aus vielen Teilen, sogenannten Frames. Jeder dieser Frames ist per Definition für genau 0,026 Sekunden Spielzeit verantwortlich.
Ein Frame beginnt mit einem Header, der eine Länge von 32 Bit hat. Nach jedem Frameheader kann es eine Prüfsumme mit einer Länge von 16 Bit geben. Dies entscheidet sich am 16. Bit des Headers, sofern es gesetzt ist, folgt die Prüfsumme, andernfalls nicht.
Zusätzlich ist es möglich, dass am Anfang oder Ende der Datei, Metaddaten zu finden sind. Ob diese zu Beginn oder am Ende aufzufinden sind, hängt von der MP3-Version der Datei ab.

> Quellen:
> 	http://www.multiweb.cz/twoinches/MP3inside.htm
> 	http://mpgedit.org/mpgedit/mpeg_format/MP3Format.html

### Probleme bei MP3-Dateien:
Eine Herausforderung besteht nun beim Finden der einzelnen Frameheader, da diese nur anhand der elf führenden Einsen zu erkennen sind. Im Header selbst gibt es auch keinen Teil, der etwas zur Framelänge aussagt.
Außerdem kann es sein, dass die Datei mit Metadaten beginnt.

Man kann sich also weder darauf verlassen, dass die Datei mit einem Frameheader beginnt, noch kann man sich sicher sein, dass die ersten elf Einsen, die man findet, wirklich einen Header ankündigen (könnten Teil der Metadaten sein).

### Lösung der Probleme:
Beide Probleme lassen sich lösen, wenn man sich Kandidaten für Header sucht und diese mit der MP3-Spezifikation abgleicht. Sollten alle Felder mit Werten besetzt sein, die dem Standard entsprechen, kann man sich sehr sicher sein, dass man den ersten Frameheader identifiziert hat.

#### Finden eines (des ersten) Headers:
gesucht ist: 11111111 111xxxxx xxxxxxxx xxxxxxxx
1. Man sucht also ein Byte, welches dem binären Wert 11111111 entspricht. Java nutzt das Zweierkomplement zur Darstellung von Bytes. Ein Byte, bei dem jedes Bit gesetzt ist, entspricht in Java also dem dezimalen Wert -1.
2. Wenn man eine -1 gefunden hat, holt man sich das folgende Byte und wandelt es in Bits um. Sind die ersten drei Bits gesetzt, hat man einen potentiellen Frameheader gefunden.

Ab dem zweiten Header wird das Verfahren etwas leichter, da man sich die Länge des Frames errechnen kann. Im Header gibt es zwar keine Framelänge, dafür aber eine Bitrate, die für diesen Frame konstant ist. Da jeder Frame 0,026 Sekunden lang ist, würde man z.B. bei einer Bitrate von 128 Kilobit pro Sekunde eine Länge von 416 Byte erwarten.

#### Beispielrechnung zur Framelänge:
- gegeben:
	- konstante Framezeit = 0.026 Sekunden = 26 Millisekunden
	- Bitrate = 128 Kilobit pro Sekunde = 128.000 Bit pro Sekunde = 128 Bit pro Millisekunde
- Rechnung:
	- 128 Bit pro Millisekunde * 26 Millisekunden = 3328 Bit
	- 3328 Bit / 8 = 416 Byte
- Ergebnis:
	- nach dem Frameheader, der eine Länge von 4 Byte (evtl. +2 Byte für die Prüfsumme) hat, folgen 416 Datenbytes

Man kann nun also mit der errechneten Bytezahl nach dem nächsten Header suchen.
Trotzdem sollte man diesen Header wieder analysieren, damit man sicher sein kann, dass der Frame valide ist. Außerdem findet man bei der Analyse heraus, unter welcher Bitrate der nächste Frame läuft, was beim Identifizieren des nächsten Header wichtig ist.

### Aktueller Stand:
Die Methoden zum Hereinschreiben und Herauslesen der versteckten Nachricht sind geschrieben und funktionieren, sind aber noch nicht ausführlich getestet. Momentan arbeite ich am Algorithmus zum Identifizieren der Frameheader.

### Mögliche Erweiterung:
Das Problem bei diesem Vorgehen ist, dass die Nachricht sequentiell versteckt wird. Man muss also "nur" die Datenbytes finden und sich das letzte Bit angucken, um die Nachricht zu entschlüsseln. Um das zu unterbinden, kann man die Nachrichtenbits verteilen. Ein Algorithmus dazu wurde von Herrn Lubig und mir entworfen. Dieser wird beim Verstecken in PNG-Bildern genutzt und ist dementsprechend in seinem Bericht erklärt.
