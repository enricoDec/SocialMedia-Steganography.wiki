# TIKTOK
- keine API = nicht möglich

# YOUTUBE-API 
## Allgemein
- unterteilung in 1) upload, 2) suche, 3) download
- nicht möglich durch reine API Nutzung -> 3rd Party notwendig bei download
- die videolänge auf z.B. 20 sekunden beschränken wäre sinnvoll	 

## 1) upload
- public upload von Videos via Youtube-API nur möglich mit Prüfung von google
 (public upload notwendig damit man die Videos überhaupt finden kann)(Prüfungsdauer 4-6 Wochen, ich habe keine Ahnung was hier die Kriterien sind, 
  man muss jedoch ein Video einsenden wie/wozu man den Upload verwendet : "Reichen Sie ein YouTube-Video ein, in dem gezeigt wird, 
  wie Sie die Daten aus diesen Bereichen in der Anwendung nutzen möchten.")
- falls Prüfung erfolgreich trotzdem relativ limitiert: Google gibt pro Tag 10 000 "Quotas" - 1 Upload kostet 1600 Quotas d.h. pro Tag maximal 6 Uploads (9600 Qoutas)
- upload titel muss "einzigartig" sein um das video überhaupt auffindbar zu machen ( sonst wird nach meistgeklickten oder andrne faktoren sortiert)

## 2) suche
- möglich via Youtube-API 
- begrenzt durch Quotas : 1 Search-Abfrage 100 Quotas
- suchwort/titel muss ziemlich genau dem upload titel entsprechen um gefunden zu werden 

## 3) download
- nicht gewünscht von Google daher auch keine API Lösung möglich -> 3rd Party notwendig -> Ich verwende dafür eine YT-Downloader Website (ymp4.download) 
	-"steife" Implementierung (falls die dafür verwendete Website ihre URLs, die Funktionsweise, ihre HTML response abändert, ganz ausfällt usw. 
         funktioniert der Download nicht mehr)
- rechtlich problematisch
- 3rd Party Ansatz via website "https://ymp4.download/" (schon funktionsfähig)
- es gibt keine pure Java Library mehr die das downloaden eines Youtube Videos übernimmt, ich habe bisher nur Android Projekte dazu auf GitHub gesehen diese jedoch noch nicht gelesen (weiterer möglicher Ansatz)



# Dailymotion