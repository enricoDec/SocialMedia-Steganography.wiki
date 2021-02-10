## Tumblr (Mario Fenzl)
### Allgemein

Tumblr ist eine Platform für Blogs mit der Möglichkeit verschiedene Dateiformate zu posten.

Um die API von Tumblr zu verwenden muss auf der Tumblr Homepage unter https://www.tumblr.com/oauth/apps eine 
Anwendung registriert werden um den consumer_key und das consumer_secret zu erhalten welche für die Anmeldung und 
Authorisierung benötigt werden. Zusätzlich muss eine Callback-Url angegeben werden zu der der User nach erfolgter Anmeldung
umgeleitet wird. Um Anfragen an die API zu stellen bietet Tumblr verschiedene SDKs, unter anderem auch eine 
für Java namens "Jumblr"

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

Da zum login bei Tumblr über OAuth1 eine Interaktion durch den Nutzer nötig ist wurde hierfür eine Methode implementiert welche den Nutzer über Konsolen Ein- und Ausgabe durch den Login-Vorgang leitet.

```java
    public void login()throws InterruptedException, ExecutionException, IOException {...}
```
Zunächst wird der/die Nutzer/in gebeten den User-/Blognamen unter welchem gepostet werden soll anzugeben, dieser wird für alle folgenden Anfragen benötigt.

Im nächsten Schritt erhält man anhand des Consumer-Key und -Secret einen unauthorisierten Request Token aus dem nun eine Authorization-URL zur Authorisierung generiert und in der Konsole ausgegeben wird.
Unter der erhaltenen URL muss der User sich nun mit seinen Daten anmelden und die Anwendung authorisieren.
Der User wird nun zur angegebenen Callback URL weitergeleitet. An die Callback URL angehängt befindet sich der 
oAuth-verifier der nun kopiert und in der Konsole wieder eingefügt werden muss. Der Verifier und RequestToken werden anschließend gegen den endgültigen Access Token getauscht. Dieser besteht wiederum aus zwei Token, dem AccessToken und dem AccessTokenSecret, welche zeitlich unbegrenzt gültig sind, bis ein neues Paar erstellt wird, und für spätere Anfragen in der aktuellen Tumblr Instanz gespeichert werden. 

Sollte dieser Vorgang über die Konsole nicht gewünscht/benötigt sein wurden ausserdem Methoden implementiert welche nur die einzelnen Schritte davon abbilden. 

```java
    public void setBlogname(String blogname){...}
```
zum setzen des Blogname.

```java
    public String  getAuthorizationURL() throws InterruptedException, ExecutionException, IOException {...}
```
Generiert anhand des ConsumerKey und ConsumerSecret einen RequestToken und darauf basierend die Authorization-URL welche anschließend für die manuelle Nutzerinteraktion verwendet werden kann. 

Ist der Login Vorgang abgeschlossen und der verifier aus der Callback URL bekannt kann folgende Methode aufgerufen werden um den RequestToken und Verifier gegen den Accesstoken zu tauschen.

```java
    public void getAccessTokenAndSecret(String verifier) throws InterruptedException, ExecutionException, IOException{...}
```
#### Posten
Zum Posten wird das von Tumblr zur Verfügung gestellte Jumblr SDK verwendet. Unter Verwendung von Jumblr können ganz
einfach Posts erstellt und bei Tumblr geuploaded werden.
Beim Aufruf dieser Methoden wird zunächst überprüft ob ein Token vorhanden ist, ist dies nicht der Fall wird zuerst die oben beschriebene ``login()`` Methode aufgerufen
 
Grundsätzlich werden die Datenformate PNG, GIF, MP3 und MP4 unterstützt wobei jedoch nur mit PNG und MP3 auch eine Steganographische Bearbeitung möglich ist.

PNG posten (steganography möglich):
```java
    public void getAccessTokenAndSecret(String verifier) throws InterruptedException, ExecutionException, IOException{...}
```

MP3 posten (steganography möglich):
```java
    public void getAccessTokenAndSecret(String verifier) throws InterruptedException, ExecutionException, IOException{...}
```

PNG posten:
```java
    public void getAccessTokenAndSecret(String verifier) throws InterruptedException, ExecutionException, IOException{...}
```

PNG posten:
```java
    public void getAccessTokenAndSecret(String verifier) throws InterruptedException, ExecutionException, IOException{...}
```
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