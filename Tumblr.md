## Tumblr (Mario Fenzl)
### Allgemein

Tumblr ist eine Platform für Blogs mit der Möglichkeit verschiedene Dateiformate zu posten.

Um die API von Tumblr zu verwenden muss auf der Tumblr Homepage unter https://www.tumblr.com/oauth/apps eine 
Anwendung registriert werden um den consumer_key und das consumer_secret zu erhalten welche für die Anmeldung und 
Authorisierung benötigt werden. Zusätzlich muss eine Callback-Url angegeben werden zu der der User nach erfolgter Anmeldung
umgeleitet wird. Um Anfragen an die API zu stellen bietet Tumblr verschiedene SDKs, unter anderem auch eine 
für Java namesn "Jumblr"

Um den Consumer Key und das Consumer Secret in der Bibliothek verfügbar machen zu können wurde dafür jeweils eine statische Variable eingeführt.

```java
    private static String consumerKey;
    private static string consumerSecret
```
diese müssen vor Verwendung der Klasse folgendermaßen gesetzt werden und sind anschließend für alle erzeugten Objekte verfügbar:

```java
    Tumblr.setConsumerKey(consumerKey);
    Tumblr.setConsumerSecret(consumerSecret);
```


#### Anmelden
Tumblr verwendet zur Anmeldung den OAuth-1 Standard. Für die Umsetzung des OAuth1 Authorization Flow wird die 
Bibliothek Scribejava(https://github.com/scribejava/scribejava) verwendet. 

Im ersten Schritt erhält man nach Angabe des Consumer-Key und -Secret einen unauthorisierten Request Token aus dem nun eine URL zur Authorisierung generiert wird
Unter der erhaltenen URL muss der User sich nun mit seinen Daten anmelden und die Anwendung authorisieren.
Der User wird nun zur angegebenen Callback URL weitergeleitet. An die Callback URL angehängt befindet sich der 
oAuth-verifier der zusammen mit dem Request Token nun gegen den endgültigen Acces Token getauscht werden kann.
#### Posten
Zum Posten wird das von Tumblr zur Verfügung gestellte Jumblr SDK verwendet. Unter Verwendung von Jumblr können ganz
einfach Posts erstellt und bei Tumblr geuploaded werden.
#### Suchen
Zur Suche wird ebenfalls Jumblr verwendet. Tumblr erlaubt nur die Rückgabe der letzten 20 Posts mit einem bestimmten Keword.
Da Jumblr nicht nur den Upload von Bild, Video und Audio Dateien ermöglicht sondern
bspw. auch reinen text und die Suche nach Keywords auch Kommentare und Antworten enthält werden die zurückgegebenen Posts
erst nach den richtigen Typen gefiltert und für die übrigen eine Short-URL zurückgegeben.
#### Downloaden
Der Download wird im weiteren Verlauf implementiert.



### Weiteres Vorgehen
Als nächstes kümmere ich mich um den Download der Bilder und eine sinnvolle Strategie zum regelmäßigen suchen nach Keywords
um trotz der maximal 20 Posts trotzdem alle relevanten zu erhalten (Stichwort möglichst seltene Keywords).

Testen abschließen