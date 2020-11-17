# Bild Steganografie

## Henk

### Allgemein

### Bisheriges Vorgehen

### Probleme

### Weiteres Vorgehen

## Selina

### Allgemein
#### JPEG
JPEG ist ein verlusbelastetes Datenformart mit einem starken Kompressionsalgorithmus. Der grad des Verlustes lässt sich bei der Kompression Parametrisieren (Qualitätsfaktor 1 = hoher Verlsut, Qualitätsfaktor 10 = niedriger Verlust)

**Die JPEG Kompression findet in fünf Schritten statt:**
1. Transformation aus RGB in einen geeigneten Farbraum(optional, verlustfrei)
2. Chroma Subsampling(verlustfrei)
3. Anwendung diskreter Cosinus Transformation(verlustfrei)
4. Quantisierung(verlust)
5. Entropiekodierung(verlustfrei)

#### GIF
GIF ist wie auch PNG ein verlustfreies Bildformat. Es kann Transparenz darstellen und Animationen erzeugen. Es kann 265 verschieden Farben darstellen(weniger als JPEG).

### Bisheriges Vorgehen
#### JPEG
1. Ansatz
* Zuerst wurde versucht die Bytes direkt in das Codierte JPEG Format einzubeten. Dies war jedoch nicht möglich, da durch die Kodierung kleine         Änderungen zu großen Bildfehlern führen können oder zu einem Fehler beim Einlesen des JPEGs.
2. Least Significant Bit(LSB)
* Im weiteren Verlauf wurde das JPEG mit Javas **BufferedImage** decodiert und anschlißend das LSB der einzelnen Farbwerte verändert.
3. Henk-Algorithmus
* Das Bild wurde mit dem **BufferedImage** decodiert und die Farbwerte mit dem Henkalgorithmus verändert.

#### GIF 
Ein einzelnes GIF lässt sich wie andere verlustfreie Datenformate (z.B. PNG) mithilfe von **BufferedImage** auslesen und steganographisch bearbeiten. 

Mit einem animierten GIF ist dies nicht möglich.
Animierte GIFs können mit einem Zerlege Algorithmus in ihre einzelnen Frames aufgespalten werden. Nun können diese mit den oberen Algorithmen bearbeitet werden und anschließend mit einem GIF Sequenzer wieder zusammengeführt werden.

Bisherige Implementierungen haben es möglich gemacht, dass Gif nach der Zerlegung ohne größere Bildfehler wieder zusammen zu führen. Bisher wurde noch nicht getestet ob aus diesen Gifs die Steganographischen Informationen herausgelesen werden können.

Für die Zerlegeung werden zwei Implementierungen genutzt. Die erste ist der Java ImageIO Reader. Dieser führt bei einigen GIFs zu einer IndexOutOfBounce Exception. In der zweiten Implementation wird daher die Klasse [GifDecoder](https://github.com/DhyanB/Open-Imaging) von Dhyan Blum für die Zerlegung benutzt.

### Probleme
#### JPEG
Keine der genannten Ansätze kann für JPEG in der jetzigen Form umgesetzt werden. JPEG ist ein verlustbehaftetes Datenformat und daher können kleine Änderungen bei der encodierung verloren gehen.

### Weiteres Vorgehen
#### JPEG
* JPEG kommt im Moment nicht als mögliches Datenformat in Frage
* Eventuell lässt sich das JPEG in ein verlustfreies JPEG umwandeln, alledings ist es sehr wahrscheinlich, dass es beim Hochladen auf eine Social Media Seite erneut verlustbehaftet komprimiert wird. Das kann bei Bedarf nochmal getestet werden.
* Einen De- und Encoder schreiben der die Quantisierung der versteckten Daten umgeht. Dies ist sehr aufwendig und erfordert viel wissen um die Kompressionsalgorithmen hinter JPEG.
* Möglich ist es jedoch, so gibt es z.B das Programm [jphide](https://github.com/h3xx/jphs) um Dateien in einer JPEG Datei zu verstecken.

#### GIF
* Für die einzelnen steganografischen GIF Frames sind Tests nötig, außerdem muss getestet werden ob beim zusammensetzen der Frames die Informationen erhalten bleiben.

# Audio Steganografie

## Richard

### Allgemein

Ich habe mich die letzten Wochen mit dem Verstecken von Bytes in Audioformaten und speziell in MP3-Dateien beschäftigt. Dabei habe ich zwei Ansätze herausarbeiten können:

### Ansatz 1 - Nutzen der Java Audioklassen

In Java gibt es Klassen, die dazu dienen Audiodateien einzulesen und abzuspielen. Hierbei bestehen aber einige Probleme:
1.  Diese Klassen dienen nur zum Einlesen des Formats, der Frameanzahl, des Encodings und ähnlichem. Diese Informationen helfen leider nicht beim Verstecken von Nachrichten.
2. Es gibt zwar einen AudioFileReader und -Writer, diese sind aber abstrakt und müssen demnach selbst implementiert werden.
3. Die Javaklassen unterstützen von den bekannten Audioformaten nur die .wav-Dateien. Diese enthalten nur die "Rohdaten" für die Tonspur(en) und sind deshalb relativ groß.

Zusammenfassend kann ich also sagen, dass die Audioklassen in Java nur mehr Aufwand bedeuten, als wenn man einen eigenen Algorithmus schreibt. Deshalb habe ich diesen Ansatz verworfen.

### Ansatz 2 - Manuelle Bitänderung (mit MP3)

#### Idee:
Die Idee hierbei ist, dass von Datenbytes nur das letzte Bit (entsprechend der zu versteckenden Daten) geändert wird.
Da man die Datei direkt verändert, wird keine Kompression durchgeführt, wie es z.B. beim Konvertieren einer WAV- in eine MP3-Datei der Fall wäre. Somit ist die verlustbehaftete Kompression des MP3-Formats zumindest beim Verstecken und Herauslesen irrelevant. Trotzdem kann die Nachricht natürlich beim Hochladen in ein soziales Netzwerk verloren gehen.
Da man die Datei an sich nicht verändern möchte, dürfen keine essenziellen Bytes (z.B. Header) verändert werden. Der erste Schritt ist also das Finden der reinen Datenbytes.


#### Aufbau von MP3-Dateien:
Um die Datenbytes im MP3-Format zu finden, müssen wir uns den Aufbau der Datei angucken.
MP3-Dateien bestehen aus vielen Teilen, sogenannten Frames. Jeder dieser Frames ist per Definition für genau 0,026 Sekunden Spielzeit verantwortlich.
Ein Frame beginnt mit einem Header, der eine Länge von 32 Bit hat. Nach jedem Frameheader kann es eine Prüfsumme mit einer Länge von 16 Bit geben. Dies entscheidet sich am 16. Bit des Headers, sofern es gesetzt ist, folgt die Prüfsumme, andernfalls nicht.
Zusätzlich ist es möglich, dass am Anfang oder Ende der Datei, Metaddaten zu finden sind. Ob diese zu Beginn oder am Ende aufzufinden sind, hängt von der MP3-Version der Datei ab.

### Probleme

#### Herausforderungen bei MP3-Dateien:
Eine Herausforderung besteht nun beim Finden der einzelnen Frameheader, da diese nur anhand der elf führenden Einsen zu erkennen sind. Im Header selbst gibt es auch keinen Teil, der etwas zur Framelänge aussagt.
Außerdem kann es sein, dass die Datei mit Metadaten beginnt.

Man kann sich also weder darauf verlassen, dass die Datei mit einem Frameheader beginnt, noch kann man sich sicher sein, dass die ersten elf Einsen, die man findet, wirklich einen Header ankündigen (könnten Teil der Metadaten sein).

#### Lösung der Probleme:
Beide Probleme lassen sich lösen, wenn man sich Kandidaten für Header sucht und diese mit der MP3-Spezifikation abgleicht. Sollten alle Felder mit Werten besetzt sein, die dem Standard entsprechen, kann man sich sehr sicher sein, dass man den ersten Frameheader identifiziert hat.

##### Finden eines (des ersten) Headers:
gesucht ist: 11111111 111xxxxx xxxxxxxx xxxxxxxx
1. Man sucht also ein Byte, welches dem binären Wert 11111111 entspricht. Java nutzt das Zweierkomplement zur Darstellung von Bytes. Ein Byte, bei dem jedes Bit gesetzt ist, entspricht in Java also dem dezimalen Wert -1.
2. Wenn man eine -1 gefunden hat, holt man sich das folgende Byte und wandelt es in Bits um. Sind die ersten drei Bits gesetzt, hat man einen potentiellen Frameheader gefunden.

Ab dem zweiten Header wird das Verfahren etwas leichter, da man sich die Länge des Frames errechnen kann. Im Header gibt es zwar keine Framelänge, dafür aber eine Bitrate, die für diesen Frame konstant ist. Da jeder Frame 0,026 Sekunden lang ist, würde man z.B. bei einer Bitrate von 128 Kilobit pro Sekunde eine Länge von 416 Byte erwarten.

##### Beispielrechnung zur Framelänge:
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

### Bisheriges Vorgehen

Zuerst habe ich ausprobiert, wie man die MP3-Dateien am besten manipulieren kann. Dazu habe ich Methoden geschrieben, die Bytes einlesen und diese in Bitdarstellung umzuwandeln. Nun ist es mir möglich enzelne Bits von Dateien zu ändern.
Mit Hilfe dieser Methoden habe ich es geschafft, Nachrichten in ein beliebiges Bytearray zu schreiben und herauszulesen. Prinzipiell lässt sich dieser Algorithmus auf jedes beliebige Bytearray anwenden (also nicht nur auf MP3).

### Weiteres Vorgehen

Geplant ist nun dem Dateiformat (vorerst nur von MP3) entsprechend, die Datenbytes zu finden und diese zu modifizieren. Dazu müssen bei MP3, wie schon beschrieben, die einzelnen Frames identifiziert werden.
Das Problem bei diesem Vorgehen ist, dass die Nachricht sequentiell versteckt wird. Um das zu unterbinden, kann man die Nachrichtenbits verteilen. Ein Algorithmus dazu wurde von Henk Lubig und mir entworfen. Dieser wird beim Verstecken in PNG-Bildern genutzt und ist dementsprechend von Herrn Lubig erklärt worden.
Zusätzlich ist noch geplant, den Algorithmus für weitere Audioformate zu realisieren (z.B. FLAC oder WAV).


# Video Steganografie

## Enrico

### Allgemein
#### Video Container
Um genau zu sein sollten wir erst über Video Containers sprechen, da Video Dateien wie z.B MP4 nicht nur aus Video bestehen, sondern häufiger aus einer Sammlung von Video, Audio und Text. 
Allgemein gesagt ein Video Container legt eine Datenstruktur fest um mehrere multimediale Inhalte zu speichern. Diese Struktur wir dann von so genannte codecs benutzt um z.B Video oder Audio Dateien zu lesen (decodieren) und schreiben (encodieren).

#### Video Formate
Es gibt eine Reihe von Video Formate die innerhalb eines Container benutzt werden können. Jedes Video Container legt fest welche Video formate unterstützt werden. 
Zum Beispiel innerhalb eines MP4 Container dürfen unteranderem diese Video Formate benutz werden:

1. HEVC/H.265 
2. MPEG-4
3. AVC/H.264

Die meisten Formate legen irgendwelche Methoden fest um Video Dateien zu komprimieren, da ohne Komprimierung diese sehr schnell zu sehr große Dateien führen würde.

Als ich über verschiedene Formate recherchiert habe, bin ich auf das Format H.264 gestoßen.

### Bisheriges Vorgehen
#### H.264
H.264 ist ein ziemlich interessantes Format, es benutzt unteranderem so genannte Motion Vectors um die Datenmenge zu reduzieren.
Einfach gesagt anstatt ein Video als eine Folge von Selbständige Frames zu definieren, werden hauptsachlich nach 3 Arten von Frames unterschieden:

- I-Frame (Intra-Frame)
- P-Frame (Predicted-Frame)
- B-Frame (Bidirectional-frame)

I-Frame entspricht einem Standbild. Es dient als Anker.
P-Frame benötigen Informationen von vorausgegangenen I-Frame oder P-Frame. 
B-Frame sind abhängig von vorausgegangenen und folgenden I-Frame oder P-Frame. 

Diese Informationen (die Bewegung zwischen Frames sozusagen) werden von Motion Vectors abgebildet. Damit kann man oft vermeiden, dass Teile eines Frames die sich zwischen zwei oder mehrere Frames nicht ändern, nicht mehrmals in mehrere Frames gespeichert werden.

Da P-Frames und B-Frames mehrere MVs beinhalten dachte ich mir diese nur so leicht zu andern das es kaum zu erkennen sein sollte, aber genug um damit Informationen zu einbedden.

Dafür müsste ich Folge schritte schaffen:

1. Video Demux (Video und Audio trennen, Audio wollen wir original halten)
2. Einzelne Frames auswerten (I-Frames, P-Frames und B-Frames trennen, I-Frames haben keine MVs)
3. MVs von P-Frames und B-Frames verändern (Einbedden von Informationen die wir verstecken wollen)
4. Video encodieren (Frames zu ein Video)
5. Video Remux (Video und Audio wieder zusammenfügen)

### Probleme
#### Java Codecs
Es gibt nicht viele libraries die in Java geschrieben sind, die es ermöglichen Video zu decodieren und encodieren.
Eigentlich nur eine "pure" Java library, [**Jcodec**](https://github.com/jcodec/jcodec). Grund dafür ist, durch Java ist es schwer die GPU zu bedienen dadurch sind „pure“ Java libraries sehr langsam um Video zu en- und decodieren (GPUs konnen im vergleich zu einer CPU oft Video deutlich schneller encodieren [link](https://www.linkedin.com/pulse/gpu-vs-cpu-encoding-part-1-bj%C3%B6rn-isakson)).

Alle andere libraries die ich finden konnte sind Wrapper libraries für FFmpeg (eine sehr mächtige in C geschriebene Bibliothek um Video zu Streamen, entpacken und verarbeiten).
Ich hab mich erst lange mit JCodec beschäftigt und bin so weit gekommen, dass ich MVs aus Frames auslesen und ändern konnte (Punkt 3). Jedoch hab ich es nicht geschafft die Frames wieder in ein Video zu encodieren. Leider ist diese library sehr schlecht dokumentiert und die community inaktiv. Nach mehrere Tagen von lesen des source code und Frustration. Hab ich mich entschieden ein anderes Weg zu probieren.

### Weiteres Vorgehen
#### FFmpeg
[FFmpeg](https://github.com/tanersener/mobile-ffmpeg) ermöglicht ziemlich einfach aus Video Dateien Bildern zu "extrahieren". Ich hab versucht diese als PNG Bildern zu speichern und durchs ["Henk-Algorithmus"](#bild-steganografie) Informationen zu verstecken und es hat funktioniert! Problem war jetzt die Stenographische Bilder wieder so zu ein Video encodieren, dass diese auch verlustfrei später wieder decodiert werden könnten. Nach mehreren Versuchen bin ich aufs FFV1 codec gestoßen, dieses codec ist komplett verlustfrei. 
Die originale Bildern nach encodierung und decodierung sind Pixel-Identisch und die versteckten Informationen bleiben auch erhalten! FFV1 encodierte Videos kann man in ein AVI Container speichern.
Was ich jetzt noch zu machen habe:
-	Bis jetzt habe ich nur dieses manuell durch FFmpeg geschafft, ich muss ein Programm schreiben, was dieses programmatisch machen kann.
-	„Henk-Algorithmus“ so implementieren, dass nicht nur ein Bild benutzt wird um die Daten zu verstecken, sondern diese auf mehreren Bildern verteilt.
-	Theoretisch sollte dieses auch auf Android portierbar sein, muss dieses aber noch testen.
-	Interface implementieren