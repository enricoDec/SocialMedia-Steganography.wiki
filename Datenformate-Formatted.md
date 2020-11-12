# Bild Steganografie

## Henk

### Allgemein

### Bisheriges Vorgehen

### Probleme

### Weiteres Vorgehen

## Selina

### Allgemein

### Bisheriges Vorgehen

### Probleme

### Weiteres Vorgehen

# Audio Steganografie

## Richard

### Allgemein

### Bisheriges Vorgehen

### Probleme

### Weiteres Vorgehen

# Video Steganografie

## Enrico

### Allgemein
Das erste was ich probiert habe ist ein Video zu nehmen, und mir die Binäre daten durch ein Hex-Editor anzuschauen und versucht an unterschiedene stellen immer das LSB zu ändern, hab aber schnell festgelegt das das Video dadurch unlesbar wird. 

Hab damit festgelegt, das ich mir mit Video Formate deutlich mehr beschäftigen musste.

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

