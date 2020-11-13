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

### Bisheriges Vorgehen

### Probleme

### Weiteres Vorgehen

# Video Steganografie

## Enrico

### Allgemein
#### Video Container
Um genau zu sein sollten wir erst über Video Containers sprechen, da Video Dateien wie z.B MP4 nicht nur aus ein Video besteht, sondern häufiger aus einer Sammlung von Video, Audio und Text besteht. 
Allgemein gesagt ein Video Container legt eine Datenstruktur fest um mehrere multimediale Inhalte zu speichern. Diese Struktur wir dann von so genannte codecs benutzt um Video Dateien zu erstellen (encodieren) und lesen (decodieren).

#### Video Formate
Es gibt eine Reihe von Video Formate die innerhalb eines Container benutzt werden können.
Zum Beispiel innerhalb eines MP4 Container dürfen unteranderem diese Formate benutz werden:

1. HEVC/H.265 
2. MPEG-4
3. AVC/H.264

Die meisten Formate legen irgendwelche Methoden fest um Video Dateien zu komprimieren, da diese ansonsten sehr schnell sehr groß werden können.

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

Diese Informationen (die Bewegung zwischen Frames sozusagen) werden von Motion Vectors abgebildet. Damit kann man oft vermeiden, dass Teile eines Frames die sich zwischen zwei oder mehrere Frames nicht ändern wiederholt in mehrere Frames gespeichert werden.

Da P-Frames und B-Frames mehrere MVs beinhalten dachte ich mir diese nur so leicht zu andern das es kaum zu erkennen sein sollte, aber genug um damit Informationen zu einbedden.

Dafür müsste ich Folge schritte schaffen:

1. Video Demux (Video und Audio trennen, Audio wollen wir nicht verändern)
2. Einzelne Frames auswerten (I-Frames, P-Frames und B-Frames trennen, I-Frames haben keine MVs)
3. MVs von P-Frames und B-Frames verändern (Einbedden von Informationen die wir verstecken wollen)
4. Video encodieren (Frames zu ein Video)
5. Video Remux (Video und Audio wieder zusammenfügen)

### Probleme
#### Java Codecs
Es gibt nicht viele libraries die in Java geschrieben sind, die es ermöglichen Video zu decodieren und encodieren.
Eigentlich nur eine "pure" Java library Jcodec. Grund dafür ist, mit Java ist es schwer GPU oder CPU acceleration zu benutzen dadurch sind „pure“ Java libraries sehr langsam um Video zu en- und decodieren.
Alle andere libraries die ich finden konnte sind Wrapper libraries für FFmpeg (eine sehr mächtige in C geschriebene Bibliothek um Video zu Streamen, entpacken und verarbeiten).
Ich hab mich erst lange mit JCodec beschäftigt und bin so weit gekommen, dass ich MVs aus Frames auslesen und ändern konnte (Punkt 3). Jedoch hab ich es nicht geschafft die Frames wieder in ein Video zu encodieren. Leider ist diese library sehr schlecht dokumentiert und die community inaktiv. Nach mehrere Tagen von lesen des source code und Frustration. Hab ich mich entschieden ein anderes Weg zu finden.

### Weiteres Vorgehen
#### FFmpeg
FFmpeg ermöglicht ziemlich einfach aus Video Dateien Bildern zu "extrahieren". Ich hab versucht diese als PNG Bildern zu speichern und durchs "Henk-Algorithmus" zu "embedden" und es hat funktioniert! Problem war jetzt die " embedden" Bilder wieder so zu ein Video codieren, dass diese auch verlustfrei später wieder decodiert sein könnten. Nach mehrere Versuche von verschiedene codecs bin ich aufs FFV1 codec gestoßen, dieses codec ist komplett verlustfrei die originale Bildern nach codieren und decodieren sind Pixel-Identisch und die embeddede information auch! Der FFV1 codec kann man in ein AVI Container speichern.
Was ich jetzt noch zu machen habe:
-	Bis jetzt hab ich nur dieses manuell durch FFmpeg geschafft, ich muss ein Programm schreiben, was dieses programmatisch machen kann.
-	„Henk-Algorithmus“ so implementieren, dass nicht nur ein Bild benutzt wird um die Daten zu embedden, sondern diese verteilt auf mehrere Bildern encodiert.
-	Theoretisch sollte dieses auch auf Android portierbar sein, muss dieses aber noch testen.
-	Interface implementieren 

