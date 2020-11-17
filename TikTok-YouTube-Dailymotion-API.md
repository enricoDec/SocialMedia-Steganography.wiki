# TIKTOK
- keine API = nicht möglich

# YOUTUBE-API 
## Allgemein
- nicht möglich durch reine API Nutzung -> 3rd Party notwendig bei download 
- Youtubes interne Komprimierung problematisch
- konvertiert anscheinend alle Videos zu MP4

## 1) upload (nicht implementiert)
- komprimiert MP4 und in MP4 enthaltene MP3 -> Video muss so steganographiert werden das die Komprimierung keine Daten löscht  
- public upload von Videos via Youtube-API nur möglich mit Prüfung von google
 (public upload notwendig damit man die Videos überhaupt finden kann)(Prüfungsdauer 4-6 Wochen, ich habe keine Ahnung was hier die Kriterien sind, 
  man muss jedoch ein Video einsenden wie/wozu man den Upload verwendet : "Reichen Sie ein YouTube-Video ein, in dem gezeigt wird, 
  wie Sie die Daten aus diesen Bereichen in der Anwendung nutzen möchten.")
- falls Prüfung erfolgreich trotzdem relativ limitiert: Google gibt pro Tag 10 000 "Quotas" - 1 Upload kostet 1600 Quotas d.h. pro Tag maximal 6 Uploads (9600 Qoutas)
- upload titel muss relativ "einzigartig" sein um das video überhaupt auffindbar zu machen ( sonst wird nach meistgeklickten oder anderen Faktoren sortiert)

## 2) suche (implementiert)
- möglich via Youtube-API 
- begrenzt durch Quotas : 1 Search-Abfrage 100 Quotas also 100 Anfragen pro Tag
- suchwort/titel muss ziemlich genau dem upload titel entsprechen um gefunden zu werden 

## 3) download (implementiert)
- nicht gewünscht von Google daher auch keine API Lösung möglich -> 3rd Party notwendig -> Ich verwende dafür eine YT-Downloader Website (https://ymp4.download) 
	-"steife" Implementierung (falls die dafür verwendete Website ihre URLs, die Funktionsweise, ihre HTML response abändert, ganz ausfällt usw. 
         funktioniert der Download nicht mehr)
- rechtlich problematisch
- 3rd Party Ansatz via website "https://ymp4.download/" (schon funktionsfähig)
- es gibt keine pure Java Library mehr die das downloaden eines Youtube Videos übernimmt, ich habe bisher nur Android Projekte dazu auf GitHub gesehen diese jedoch noch nicht gelesen (weiterer möglicher Ansatz)



# Dailymotion
## Allgemein
- quasi 1:1 wie bei YouTube jedoch ohne die Prüfung bevor man Uploaden darf
- nicht möglich durch reine API Nutzung -> 3rd Party notwendig bei download 
- Dailymotions interne Komprimierung Problematisch
- konvertiert anscheinend alle Videos zu MP4

## 1) upload (noch nicht Implementiert)
- komprimiert MP4 und in MP4 enthaltene MP3 -> Video muss so steganographiert werden das die Komprimierung keine Daten löscht   
- falls Prüfung erfolgreich trotzdem relativ limitiert: ähnlich wie bei Youtube
- upload titel muss relativ "einzigartig" sein um das video überhaupt auffindbar zu machen ( sonst wird nach meistgeklickten oder anderen Faktoren sortiert)

## 2) suche (noch nicht implementiert)
- möglich via Dailymotion-API 
- begrenzt durch Quotas ähnlich wie bei Google
- suchwort/titel muss ziemlich genau dem upload titel entsprechen um gefunden zu werden 

## 3) download (noch nicht implementiert)
- nicht gewünscht von Dailymotion daher auch keine API Lösung möglich -> 3rd Party notwendig -> Ich verwende dafür eine Dailymotion-Downloader Website (https://ymp4.download/en4/dailymotion-video-downloader-mp4/) 
	-"steife" Implementierung (falls die dafür verwendete Website ihre URLs, die Funktionsweise, ihre HTML response abändert, ganz ausfällt usw. 
         funktioniert der Download nicht mehr)
- rechtlich problematisch
- 3rd Party Ansatz via website "https://ymp4.download/" (noch nicht Implementiert)
- es gibt keine pure Java Library mehr die das downloaden eines Dailymotion Videos übernimmt, ich habe bisher nur Android Projekte dazu auf GitHub gesehen diese jedoch noch nicht gelesen (weiterer möglicher Ansatz)


