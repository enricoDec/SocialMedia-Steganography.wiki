# Projektstudium - Verborgene Nachrichten in Social Networks mittels Steganographie 2020


### Teilnehmer:

* Enrico de Chadarevian
* Robert Dreyer
* Omar El-Issa
* Mario Fenzl
* Henk-Joas Lubig
* Richard Rudek
* Mario Teklic
* Selina Wernike

### Dozent:

* Thomas Schwotzer
# Inhalt
1. Nutzen
   1. Implementierte Funktionen
   2. Mögliche Funktionen
   3. Nicht umsetzbare Funktionen
2. Social Media API
   1. Reddit API & Imgur API
   2. Instagramm API
   3. Twitter API
   4. TikTok, YouTube und Dailymotion API
   5. Persistenz für API Keywords und Zeitpunkt der letzten Suchanfrage
2. Datenformate
   1. PNG
   2. [JPEG und GIF](#jpeg-und-gif-selina-wernike)
   3. MP3
   4. Video
***
# Nutzen
## Implementierte Funktionen
Das Erstellen von Klassen mit welchen man Datenformate steganographisch berbeiten kann.
Dazu gehört das **encodieren**, mit welchem man eine Bild und eine zu verschlüsselnde Paylaoad übergibt. Anschließend wird die Payload im Bild versteckt und dieses bearbeitete zurückgegeben.

` Code Beispiel`

Über das **Decodieren** können die im Bild versteckten Informationen wieder herausgelesen werden. Der User erhält die versteckte Payload zurück.

`Code Beispiel`

### Unterstützte Formate:
**Bildformate:**
* PNG, GIF, TIFF, BMP, ...
* GIF
```java
// Vorläufige Version liegt auf Branch JPEG, noch nich komplett implementiert
//Encode 
AnimatedGif gifUtil = new AnimatedGif();
ImageSteg steganographie = new ImageSteg();

byte[][] gifFrames = gifUtil.splitGifDecoder(gifAsByteArray);

// Nachricht wird nur im ersten Frame verschlüsselt
gifFrames[0] = steganographie.encode(gifFrames[0],new byte[] {1,2,3,4,5,6,7,8,9});
byte[] hiddenAnimatedGIF = gifUtil.sequenceGifDecoder(gifFrames);

// Decode
byte[][] gifHiddenFrames = gifUtil.splitGifDecoder(hiddenAnimatedGIF);
byte[] payload = steganographie.decode(gifHiddenFrames[0]);
 ```


**Videoformate:**
* etc...

**Audioformate:**
* MP3,...
***
## Mögliche Funktionen

## Nicht umsetzbare Funktionen
### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 
Alle Dienste die nur JPEG zulassen sind daher nicht mit dieser Bibliothek nutzbar.

# Social Media API' s
# Datenformate


## JPEG und GIF (Selina Wernike)

## Allgemein
### JPEG
JPEG ist ein verlusbelastetes Datenformart mit einem starken Kompressionsalgorithmus. Der grad des Verlustes lässt sich bei der Kompression Parametrisieren (Qualitätsfaktor 1 = hoher Verlsut, Qualitätsfaktor 10 = niedriger Verlust)

**Die JPEG Kompression findet in fünf Schritten statt:**
1. Transformation aus RGB in einen geeigneten Farbraum(optional, verlustfrei)
2. Chroma Subsampling(verlustfrei)
3. Anwendung diskreter Cosinus Transformation(verlustfrei)
4. Quantisierung(verlust)
5. Entropiekodierung(verlustfrei)

### GIF
GIF ist wie auch PNG ein verlustfreies Bildformat. Es kann Transparenz darstellen und Animationen erzeugen. Es kann 265 verschieden Farben darstellen(weniger als JPEG). Im gegensatz zu JPEG hat es eine 8 Bit Farbtiefe. Was hierbei zu beachten ist, dass ein GIF eine Farbtabelle mit 256 Einträgen besitzt, welche von den 8 Bit Zahlen referenziert wird. Die Farben in der Farbtabelle sind mit 8 Bit pro Farbkanal codiert.

## Bisheriges Vorgehen
### JPEG
1. Ansatz
* Zuerst wurde versucht die Bytes direkt in das Codierte JPEG Format einzubeten. Dies war jedoch nicht möglich, da durch die Kodierung kleine         Änderungen zu großen Bildfehlern führen können oder zu einem Fehler beim Einlesen des JPEGs.
2. Least Significant Bit(LSB)
* Im weiteren Verlauf wurde das JPEG mit Javas **BufferedImage** decodiert und anschlißend das LSB der einzelnen Farbwerte verändert.
3. Henk-Algorithmus
* Das Bild wurde mit dem **BufferedImage** decodiert und die Farbwerte mit dem Henkalgorithmus verändert.

### GIF 
Ein einzelnes GIF lässt sich wie andere verlustfreie Datenformate (z.B. PNG) mithilfe von **BufferedImage** auslesen und steganographisch bearbeiten. 

Mit einem animierten GIF ist dies nicht möglich.
Animierte GIFs können mit einem Zerlege Algorithmus in ihre einzelnen Frames aufgespalten werden. Nun können diese mit den oberen Algorithmen bearbeitet werden und anschließend mit einem GIF Sequenzer wieder zusammengeführt werden. Dafür müssen nach dem zerlegen die Metadaten des Bildes verändert werden um die einzelnen Bilder mit korrektem zeitlichen Abstand wiederzugeben.

Bisherige Implementierungen haben es möglich gemacht, dass Gif nach der Zerlegung ohne größere Bildfehler wieder zusammen zu führen. In den einzelnen Gif Frames können auch Informationen versteckt und herausgelesen werden. Dafür wurde der **Color Couple Algorithmus** genutzt. Hierbei geht der Algorithmus die Farbtabelle durch und speichert die Farbpaare mit ähnlichen Farbwerten und anderer Parität. Mit diesen Farbwerten werden die Daten mit Pixelbit versteckt und können später wieder decodiert werden.

Für die Zerlegeung werden zwei Implementierungen genutzt. Die erste ist der Java ImageIO Reader. Dieser führt bei einigen GIFs zu einer IndexOutOfBounce Exception. In der zweiten Implementation wird daher die Klasse [GifDecoder](https://github.com/DhyanB/Open-Imaging) von Dhyan Blum für die Zerlegung benutzt.

## Probleme
### JPEG
Keine der genannten Ansätze kann für JPEG in der jetzigen Form umgesetzt werden. JPEG ist ein verlustbehaftetes Datenformat und daher können kleine Änderungen bei der encodierung verloren gehen.

### GIF
Das größte Problem war einen alternativen Algorithmus zum encodieren zu finden, da man mithilfe von Bufferd Image die Farbwerte nicht direkt ändern konnte.
Dafür wurde der **Color Couple Algorithmus** entwickelt, welcher dieses Problem umgeht.

Auch das Zusammenfügen der einzelnen Frames ist umständlich, da die Metadaten für den Delay der einzelnen Bilder verändert werden müssen.

## Weiteres Vorgehen
### JPEG
* JPEG kommt im Moment nicht als mögliches Datenformat in Frage
* Eventuell lässt sich das JPEG in ein verlustfreies JPEG umwandeln, alledings ist es sehr wahrscheinlich, dass es beim Hochladen auf eine Social Media Seite erneut verlustbehaftet komprimiert wird. Das kann bei Bedarf nochmal getestet werden.
* Einen De- und Encoder schreiben der die Quantisierung der versteckten Daten umgeht. Dies ist sehr aufwendig und erfordert viel wissen um die Kompressionsalgorithmen hinter JPEG.
* Möglich ist es jedoch, so gibt es z.B das Programm [jphide](https://github.com/h3xx/jphs) um Dateien in einer JPEG Datei zu verstecken.

### GIF
* Es muss getestet werden ein animiertes GIF zu zerlegen, die Payload über alle Bilder zu verteilen und dann wieder zusammenzusetzen. Kann die Payload danach wieder ausgelesen werden sind die Tests erfolgreich.
* Es kann ebenfalls versucht werden Farben zu ergänzen, wenn die Farbtabelle nicht voll ist.

***