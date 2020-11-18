# Twitter Api

## Allgemein
1. Um die Twitter Api zu benutzen brauchen wir einen Developer Account. 
2. Nach dem erfolgreichen erstellen des Accounts erstellen wir unter der URL:https://dev.twitter.com/apps eine Applikation, setzten die Einstellung auf 'Read, Write and Access direct messages' und erhalten dann 2 Keys. 
Einen API Key und einen Secret Key. 
3. Durch die 2 Keys generieren wir den Access Token und den Access Token Secret, durch die wir die möglichkeit 
haben über Twitter zu posten. 
Außerdem benutzen wir die Twitter4j Bibliothek-> Twitter4J twitter4j-core-3.0.5.jar zu den dependencys hinzufügen.

## Post a Tweet 
Die Twitter4J Bibliothek ermöglicht es einfacher als mit der Twitter REST API Tweets zu posten. Man kann nicht nur Texte, sondern auch Bilder und Videos posten, wobei es ein Limit bei der Größe der Medien gibt.



### Media Typ & max Größe
* Image 5 MB
* GIF 15 MB
* Video 15 MB

## Searching a Tweet
Das suchen nach bestimmten Tweets oder Hashtags ist auch möglich, jedoch begrenzt.
### Einschränkung
* maximal 300 Tweets oder Retweets in der Zeit von 3 Stunden
* Tweets die älter als 9 Tage sind können nicht gesucht werden
* Die Suchanfrage sollte auf 10 Schlüsselwörter limitiert sein
* Die Suchanfragen können auch auf Komplexität limitiert sein

![](https://user-images.githubusercontent.com/59344110/99554856-f6245280-29bf-11eb-9d76-f59e164084e1.jpg)
https://developer.twitter.com/en/docs/twitter-api/v1/tweets/search/guides/standard-operators