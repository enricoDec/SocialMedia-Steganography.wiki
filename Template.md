# Nutzen
**Die Stichpunkte sind keine Überschriften sondern Denkanstöße**
## Implementierte Funktionen:
* Hier soll das stehen was schon funktioniert.

Das Erstellen von Klassen mit welchen man Datenformate steganographisch berbeiten kann.
Dazu gehört das **encodieren**, mit welchem man eine Bild und eine zu verschlüsselnde Paylaoad übergibt. Anschließend wird die Payload im Bild versteckt und dieses bearbeitete zurückgegeben.

` Code Beispiel`

Über das **Decodieren** können die im Bild versteckten Informationen wieder herausgelesen werden. Der User erhält die versteckte Payload zurück.

`Code Beispiel`

### Unterstützte Formate:
**Bildformate:**
* PNG, GIF, TIFF, BMP, ...

**Videoformate:**
* etc...

**Audioformate:**
* MP3,...

Die Interaktion mit verschieden Social Media Platformen ist über die Bibliothek ist möglich. Dies beinhaltet das **Anmelden**, **Hochladen** und **Herunterladen** von Inhalten, sowie das Subsciben zu einem Service der in regelmäßigen Abständen Daten zu einem bestimmten Keyword downloaded.

`Code Beispiel`

### Unterstützte API's
#### Name der API:
* Was ist damit möglich?
* Für welche Datenformate wurde getestet?
 
_Ein Beispiel das ich mal geschrieben hatte_
#### Reddit:
Das **Anmelden** bei Reddit funktioniert über eine automatische? Tokengenerierung mit Outh2.

Mit Reddit ist es möglich Steganograhische Daten **hochzuladen** und auch wieder **herunterzuladen**. Bisher funktionierte der Upload eines PNGs der mit dem Henk-Algorithmus steganographisch bearbeitet wurde. Nach dem Herunterladen konnten die Daten über den Algorithmus entnommen werden.

Das **Subscriben** zu einem zu einem Subreddit ist ebenfalls möglich und kann bis zu 30 Anfragen pro Minute umsetzen.

`Code Beispiel`
#### Imgur:
Ebenso wie bei Reddit läuft die **Anmeldung** über OAuth2.
`Code Beispiel`



## Mögliche Funktionen:
### Überschrift
* Was wird noch umgesetzt?
## Nicht möglich:
### Überschrift
* Alles was verworfen wurde und warum

### JPEG Steganographie
Das steghanographische Bearbeiten eines JPEGs ist nich möglich, da es sich um ein verlustbehaftetes Datenformat handelt und kleine Änderungen an den Pixelwerten bei der Kompression verloren gehen. 

# Social media API's
## Name der API (Vorname Nachname)
### Allgemein
Informationen zur API:
* Was ist es für eine Social Media?
* Bietet der Dienst eine API an?
* Welche API's wurden genutzt?
### Funktionen
* Anmelden
* Posten
* Suchen
* Downloaden
### Probleme
* Welche Funktionen waren schwierig umzusetzen und warum?
* Was funktioniert nicht und warum?
* Welche Ansätze wurden verworfen?
* Welche Probleme konnten gelöst werden

### Weiteres Vorgehen
* Was muss noch getan werden zu Vervollständigung?
# Datenformate
## Datenformat (Vorname Nachname)
### Allgemein
* Informationen zum Datenformat.
* Besonderheiten
### Bisheriges Vorgehen
* Ideen
* Was wurde bisher ausprobiert / Ansätze
* Bisheriger Ablauf
### Probleme
* Wo treten Probleme auf?
* Gibt es Lösung für die Probleme?
### Weiteres Vorgehen
* Was muss zur Vollendung getan werden?