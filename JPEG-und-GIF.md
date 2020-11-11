# JPEG
JPEG ist ein verlusbelastetes Datenformart mit einem starken Kompressionsalgorithmus. Der grad des Verlustes lässt sich bei der Kompression Parametrisieren (Qualitätsfaktor 1 = hoher Verlsut, Qualitätsfaktor 10 = niedriger Verlust)


**Die JPEG Kompression findet in fünf Schritten statt:**
1. Transformation aus RGB in einen geeigneten Farbraum(optional, verlustfrei)
2. Chroma Subsampling(verlustfrei)
3. Anwendung diskreter Cosinus Transformation(verlustfrei)
4. Quantisierung(verlust)
5. Entropiekodierung(verlustfrei)

Durch die starke Kompression und Lauflängenkoodierung lässt sich nicht einfach etwas in den komprimierte Byte-Array des JPEGs einfügen. Dies führt meistens dazu, dass das JPEG nicht korrekt eingelesen werden kann oder das Großflächige Fehler entstehen.

Das Bild muss demnach erst decodiert werden um die entsprechenden Steganografischen Änderungen einzufügen. Dies wurde bisher mit dem **BufferedImage** der Java Bibliothek versucht.


## Tests
Getestet wurde mit dem:
*  Bit-Swap
* "Least Significant Bit"-Algorithmus

Bei beiden Algorithmen konnte die versteckte Information nicht mehr aus der Datei herausgelesen werden. Es liegt nahe, das die Änderungen bei der Quantisierung verloren gingen.

## Lösung

* Eventuell lässt sich das JPEG in ein verlustfreies JPEG umwandeln, alledings ist es sehr wahrscheinlich, dass es beim Hochladen auf eine Social Media Seite erneut verlustbehaftet komprimiert wird. Das kann bei Bedarf nochmal getestet werden.
* Einen De- und Encoder schreiben der die Quantisierung der versteckten Daten umgeht. Dies ist sehr aufwendig und erfordert viel wissen um die Kompressionsalgorithmen hinter JPEG.
* Möglich ist es jedoch, so gibt es z.B das Programm [jphide](https://github.com/h3xx/jphs) um Dateien in einer JPEG Datei zu verstecken.

# GIF
GIF ist wie auch PNG ein verlustfreies Bildformat. Es kann Transparenz darstellen und Animationen erzeugen. Es kann 265 verschieden Farben darstellen(weniger als JPEG).
Ein einzelnes GIF lässt sich wie andere verlustfreie Datenformate (z.B. PNG) mithilfe von **BufferedImage** auslesen und steganographisch bearbeiten. 

Mit einem animierten GIF ist dies nicht möglich.

## Tests
Getestet wurde mit dem:
* Bit-Swap
* "Least Significant Bit"-Algorithmus
Beide Algorithmen können Daten in einem einzelnen GIF verstecken.

Animierte GIFs können mit einem Zerlege Algorithmus in ihre einzelnen Frames aufgespalten werden. Nun können diese mit den oberen Algorithmen bearbeitet werden und anschließend mit einem GIF Sequenzer wieder zusammengeführt werden.

Bisherige Implementierungen haben es möglich gemacht, dass Gif nach der Zerlegung ohne größere Bildfehler wieder zusammen zu führen. Bisher wurde noch nicht getestet ob aus diesen Gifs die Steganographischen Iformationen herausgelesen werden können.

Für die Zerlegeung werden zwei Implementierungen genutzt. Die erste ist der Java ImageIO Reader. Dieser führt bei einigen GIFs zu einer IndexOutOfBounce Exception. In der zweiten Implementation wird daher die Klasse [GifDecoder](https://github.com/DhyanB/Open-Imaging) von Dhyan Blum für die Zerlegung benutzt.

