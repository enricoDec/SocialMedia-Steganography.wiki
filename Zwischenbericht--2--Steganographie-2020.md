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

================================================================================================

# Social Media API' s
## Imgur (Mario Teklic)

## Allgemein
Informationen zur API:
### Was ist es für eine Social Media?
Imgur ist ein Filehostingdienst sowie "eine kommentargetriebene Soziale Gemeinschaft".
Nutzer können Bilder unter Angabe von Hashtags und Beschreibungen hochladen und der Öffentlichkeit zur Verfügung stellen.
Der Upload geht auch anonym. Nachteil ist dann aber, dass man das Bild nicht publizieren kann und es somit durch die Suche nicht auffindbar ist.

### Bietet der Dienst eine API an?
Ja der Dienst bietet eine API an.
https://api.imgur.com/
Es ist nötig, eine App auf Imgur zu erstellen, um requests auf die API zu machen.
Die API ist gut dokumentiert und bietet sehr viele Endpunkte, welche für unsere Zwecke ausreichend sind.

### Welche API's wurden genutzt?
Imgur API

## Funktionen
### Anmelden
Anmeldung funktioniert über OAuth2. Wurde in der Android App implementiert. Mehr dazu unter Android App Unterpunkt.

```java
//Setup
SocialMedia socialMedia = new Imgur();
socialMedia.setToken(new Token("e1e5f0ff327cb45aa5440f456297317cbcb77859", 100));
```
Der Accesstoken wird im Imgurobjekt gesetzt, welche das öffentliche posten ermöglicht.

### Posten
Posten in Imgur ist auch für anonyme Benutzer möglich, welches sich die SocialMedia Implementation von Reddit zu nutze macht. (Siehe Reddit)

Möchte man öffentlich posten, benötigt man einen validen Accesstoken.
Zunächst lädt man ein Bild hoch:
```java
public boolean postToSocialNetwork(byte[] media, String keyword);
```

Anschließend wird nach erfolgreichem hochladen das Bild öffentlich gemacht:
```java
private boolean shareWithCommunity(ImgurPostResponse postResponse, String keyword);
```
Die ImgurPostResponse wird durch den post-request in der Methode postToSocialNetwork() generiert und an die Methode
shareWithCommunity() weitergeleitet.

### Suchen
Auf Imgur ist das Suchen auch ohne Accesstoken möglich.
Es wird bei jeder Suche pro Keyword der Timestamp des letzten gefundenen Posts gespeichert.
Bei der nächsten Suche werden die Suchtreffer dann zunächst sortiert und alte Elemente anhand der Timestamps eliminiert.

```java
    @Override
    public List<byte[]> getRecentMediaForKeyword(String keyword) {
        return Optional.ofNullable(this.imgurSubscriptionDeamon.getRecentMediaForSubscribedKeywords(keyword))
                .orElseGet(Collections::emptyList)
                .stream()
                .map(entry -> BlobConverterImpl.downloadToByte(entry.getUrl()))
                .collect(Collectors.toList());
    }
```

Werden (neue) Einträge gefunden, werden diese direkt heruntergeladen und als byte[]-Liste zurückgegeben.
Falls keine gefunden werden, wird eine leere Liste zurückgegeben.

### Downloaden
Da vor dem downloaden sortiert und eliminiert wird, werden nur Daten heruntergeladen, welche Potenzial haben, neue verborgene Daten zu besitzen.

### Subscriben 

Imgur besitzt einen `ImgurSubscriptionDeamon`, welcher im wenn gewünscht, selbst definierten Intervall, im Hintergrund und in einem eigenen Thread, nach neuen Posts sucht. 
Der Deamon geht dabei jedes mit 

```java
    @Override
    public boolean subscribeToKeyword(String keyword) {
        this.imgurUtil.storeKeyword(IMGUR, keyword);
        listen(DEFAULT_INTERVALL);
        return true;
    }
```
persistierten Keywords in Imgur durch, lädt gefundene neue Posts herunter und kann diese als byte[]-Liste weiter zum dekodieren zurückgeben. 

Das Suchintervall lässt sich mit folgender Methode einstellen:

```java
    public void listen(Integer interval) {
        if (!executor.isShutdown())
            executor.shutdown();

        if (interval == null) {
            executor.scheduleAtFixedRate(this.imgurSubscriptionDeamon, 0, 5, TimeUnit.MINUTES);
        } else {
            executor.scheduleAtFixedRate(this.imgurSubscriptionDeamon, 0, interval, TimeUnit.MINUTES);
        }
    }
```
Der Parameter `interval` ist hier in Minuten anzugeben.

## Probleme

### Welche Funktionen waren schwierig umzusetzen und warum?
-

### Was funktioniert nicht und warum?
-

### Welche Ansätze wurden verworfen?
-

### Welche Probleme konnten gelöst werden
-

## Weiteres Vorgehen
### Was muss noch getan werden zu Vervollständigung?
Es muss im Interface noch eine Methode zum einstellen des Suchintervalls geben, oder man einigt sich alle 5 Minuten zu prüfen.
Dadurch dass bei Reddit nicht direkt alles runtergeladen werden muss, sondern vorab geprüft werden kann, welche Bilder runtergeladen werden müssen,
wäre es völlig in Ordnung alle 5-10 Minuten zu prüfen.

Testing beenden.

# Reddit (Mario Teklic)

## Allgemein

Informationen zur API:
### Was ist es für eine Social Media?
Reddit ist ein Social Media Netzwerk, auf dem registrierte Nutzer Posts erstellen können.
Hier können dann Bilder und Links geteilt werden. Dies geschieht immer in einem "Subreddit".
Ein Subreddit repräsentiert praktisch eine Art Thema, zu dem sich Benutzer die etwas dazu beitragen wollen/können
Sachen posten können. 
Einen Subreddit können nur Accounts erstellen, welche älter als 30 Tage sind und welche ein bestimmtes Karma besitzen.
Karma kann gesammelt werden, indem Posts positiv bewertet werden. Posts können auch negativ bewertet werden.
Unter anderem ist bei einem Subreddit einstellbar, ob Nutzer z.B. Bilder posten können oder nur der Subredditeigentümer.
Subreddits werden unter dem Punkt Reddit, auch als Keywords oder Hashtags bezeichnet.

### Bietet der Dienst eine API an?
Reddit bietet eine API an, welche an einigen Stellen nicht allzu gut dokumentiert wurde und auch nicht immer 100% up-to-date ist.
https://www.reddit.com/dev/api/
Es ist nötig eine App auf Reddit zu erstellen, um requests auf die API zu machen.

### Welche API's wurden genutzt?
Reddit API

## Funktionen
### Anmelden
Anmeldung mit OAuth2 ist möglich und wurde in der Android App/in dem AAR realisiert.
Siehe mehr zur Android App unter dem Unterpunkt Android App.

### Posten
Posten ist möglich, wenn man einen validen OAuth2 Token besitzt und dem Social Media Objekt hinzugefügt hat.

```java
//Setup
SocialMedia socialMedia = new Reddit();
socialMedia.setToken(new Token("8d62001c17c74e223cda94f9f86d00bca60f5009", 100));
````
Der erste Parameter ist ein OAuth2 Accesstoken, der zweite soll die Zeit darstellen, wie lange der Token noch valide ist.
Er kann ignoriert werden, da der Token automatisch nach 60 Minuten von der Android App refreshed wird.

Intern, benutzt das Redditobjekt, Imgur als Uploadservice.
Anschließend wird das Bild bei Reddit in einem Post verlinkt und erscheint dort als Bild, welches runterladbar ist.

Nachdem man das Setup ausgeführt hat (den Token zum SocialMedia Objekt hinzugefügt hat), kann man nun folgendermaßen Bilder posten:

```java
        //Carrier, Payload
        byte[] byts = BlobConverterImpl.downloadToByte("https://compress-or-die.com/public/understanding-png/assets/lena-dirty-transparency-corrected-cv.png");
        String payload = "This is a secret message which was built by ProjectStudiumSteganography";

        //Encode and Post
        sms.encodeAndPost(socialMedia, byts, payload.getBytes());
```

Zur Methode `encodeAndPost` wird es einen eigenen GitHub Artikel geben, sobald dort alle Funktionalitäten geklärt und implementiert wurden.

Der Loggerouput sieht während des Vorgangs folgendermaßen aus:

```
Dez. 08, 2020 11:56:01 VORM. apis.reddit.RedditUtil isImageUploadAllowed
INFO: Response Code: 200. No error.
Dez. 08, 2020 11:56:03 VORM. apis.imgur.Imgur uploadPicture
INFO: Successfull uploaded anonymously.
URL: https://i.imgur.com/AKrioOX.png
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Response code: 200
Dez. 08, 2020 11:56:04 VORM. apis.reddit.Reddit postToSocialNetwork
INFO: Uploaded: https://www.reddit.com/r/test/comments/k928l6/hello_world/
```

Zunächst wird geprüft, ob beim ausgewählten Hashtag/Subreddit ein Upload vom Nutzer möglich ist.
Danach wird ein Bild bei Imgur anonym hochgeladen und schließlich bei Reddit gepostet.

### Suchen
Gesucht werden kann anonym in jeglichen Subreddits. Hierfür ist kein Token notwendig.
Bei jeder Suche wird (pro Keyword/Hashtag/Subreddit) der Timestamp des letzten gefundenen Posts gespeichert.
Anhand dieses Timestamps, wird bei der nächsten Suchen geprüft, ob neue Posts vorhanden sind oder nicht.

### Downloaden
Downloaden ist ebenfalls auch für Nutzer ohne Token möglich.
Es werden nur Medien heruntergeladen, welche nach sortieren und eliminieren während der Suche (siehe Vorgang während einer Suche), übrig bleiben.

```java
socialMedia.getRecentMediaForKeyword(keyword);
```
Über diesen Aufruf wird nach neuen Posts zu einem Keyword in Reddit gesucht.

### Subscriben
Zum Subscriben besitzt das Redditobjekt ein `RedditSubscriptionDeamon`, welcher stets im Hintergrund und in einem eigenen Thread läuft. Somit wird nichts blockiert.
Er wird mit einem `ScheduledExecutorService`, alle 5 Minuten (falls nicht anders eingestellt) ausgeführt und prüft dann in Reddit, ob es irgendwelche neuen Posts zu den gespeicherten Keywords gibt.

Zum hinzufügen eines Keywords und starten des Suchintervalls, muss folgendes aufgerufen werden:

```java
    @Override
    public boolean subscribeToKeyword(String keyword) {
        this.redditUtil.storeKeyword(REDDIT, keyword);
        listen(DEFAULT_INTERVALL);
        return true;
    }
```

Zum einstellen des Suchintervalls kann folgende Methode aufgerufen werden:

```java
public void listen(Integer interval);
```

Das Interval ist hier in Minuten anzugeben.

## Probleme
### Welche Funktionen waren schwierig umzusetzen und warum?
Upload war nicht ersichtlich durch die Dokumentation. Es gibt wohl Wege, direkt auf Reddit hochzuladen.
Diese sind aber nicht dokumentiert und somit wohl eventuell auch nicht vorgesehen.

### Was funktioniert nicht und warum?
-

### Welche Ansätze wurden verworfen?
Direkter Redditupload

### Welche Probleme konnten gelöst werden
Alternativ durch Imgurupload sehr gut handhabbar.


## Weiteres Vorgehen
### Was muss noch getan werden zu Vervollständigung?

Es muss im Interface noch eine Methode zum einstellen des Suchintervalls geben, oder man einigt sich alle 5 Minuten zu prüfen.
Dadurch dass bei Reddit nicht direkt alles runtergeladen werden muss, sondern vorab geprüft werden kann, welche Bilder runtergeladen werden müssen,
wäre es völlig in Ordnung alle 5-10 Minuten zu prüfen.

Testing beenden.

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