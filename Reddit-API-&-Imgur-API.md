## Mario

## Momentaner Status

**Reddit implementiert**

* OAuth2 Login
* Bilderupload
* Download
* Subscription* 

**Imgur implementiert**
* OAuth2 Login
* Bilderupload
* Download
* Subscription* 

**Imgur Todo:**
* Videoupload falls Steganographie in Videos realisiert wird.

_*Subscription als Hintergrund-Deamon: automatische Abfrage nach x (einstellbar) Minuten ohne Mainthread zu blockieren._


## Reddit

### Login

OAuth2, implementiert in unserer Android App/AAR
Nur für Posts nötig. Subscrubition und Download geht auch ohne.

### Suche

Man kann jegliche Seite mit dem Suffix ".json" bzw. "/.json" aufrufen. Dort sind dann jegliche Informationen im JSON Format.
So kann man dann also auch eine Suche auswerten, indem man den Suchlink mit .json aufruft und sich den body anschaut.
Dafür hab ich ein POJO geschrieben. Mit GSON wird der String dann zum Objekt geparsed.

### Download

Mehrere Downloadlinks im POJO verfügbar mit unterschiedlichen Auflösungen.
Dennoch ist im jedem Bild eine Komprimierung vorhanden.
Beispiel: Upload über Imgur 69.008 Bytes. Nach Posten auf Reddit und anschließenden runterladen 68.982 Bytes. Das sind 26 Bytes weniger.

### Posten

Möglich, indem man als Uploadplatform Imgur nimmt. Direkter Upload zu Reddit ist offiziell nicht möglich.
Bei Reddit wird das Bild dann als PNG oder JPG gespeichert (über Parameter einstellbar).
Posten nur mit gültigen Token also nur angemeldet möglich.
Posten in einigen Subreddits nicht erlaubt. Es wird vor upload geprüft, ob subreddit uploads zulässt.

### Subscriben

Subscriben über "Subreddit" möglich. In dem man alle x Minuten die neuesten x Posts auswertet und die Uploadzeiten vergleicht.

### Zugriffslimitierung

Pro User 30 API Signed-in-Requests pro Minute.

### Formate

JPG, PNG

***


## Imgur

### Login

OAuth2, implementiert in unserer Android App/AAR
Anmeldung zum posten nötig, wenn die Bilder über die Suche auf Imgur gefunden werden sollen.

### Suche

Möglich durch body auswerten. Es wird ein JSON String zurückgegeben. Dafür hab ich ein POJO geschrieben. Mit GSON wird der String dann zum Objekt geparsed.

### Download

1 Downloadlink im POJO verfügbar.

### Posten

Bild wird beim ersten mal posten komprimiert. Laut Diskussionen in Foren wird es von png zu jpg konvertiert und dann wieder als png zur Verfügung gestellt.
Aufgefallen ist mir, dass wenn man ein Bild 1x hochlädt, danach runterlädt und dieses Bild dann wieder hochlädt, keine Komprimierung mehr stattfindet.
Upload auch Anynom also ohne Anmeldung möglich. Dadurch können die Bilder auf Imgur aber durch die Suche nicht gefunden werden. Dennoch praktisch, da ich die Uploadfunktion bei Reddit benutze, da dort offizell kein Uploadentpoint angeboten wird.

### Subscriben

Subscriben über die Suche bzw. Suchanfrage möglich. In dem man alle x Minuten die neuesten x Posts auswertet und die Uploadzeiten vergleicht.

## Zugriffslimitierung

50 Bilder pro Stunde. (Ich denke 50 Bilder/Videos pro Stunde, das genau wurde aber leider nicht angegeben.)

### Formate 

JPEG, PNG, GIF, APNG, TIFF
MP4, MPEG, AVI, WEBM, quicktime
x-matroska, x-flv, x-msvideo, x-ms-wmv 

TODO:
Implementierung von Videouploads. Dafür wäre eine Anpassung am Interface notwendig, bei der man das gewünschte Format als Parameter übergibt.
