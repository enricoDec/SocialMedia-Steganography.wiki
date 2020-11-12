# Grundsätzliches

Instagram Graph API dient hauptsächlich der Verwaltung und Analyse einer eigenen Business/Creator Seite.
Verwendung der Graph API nötig um nach hashtags suchen zu können. 

## Requirements

- Instagram Business/Creator Account um Graph API nutzen zu können
- Facebook Seite welche mit dem Instagram Account verknüpft is
- Facebook developer account mit Zugriffsrechten zur Facebook Seite
- Registrierte Facebook App
- entwicklungs/live - Modus -> App Review für Livebetrieb
- in Entwicklungsmodus braucht jeder user Rolle in der App
- manche Funktionalitäten (hashtag media suche) nur nach App Review verfügbar

---

# Login

Login nur möglich über Facebook Login Maske
- manuell erstellt: nur für webapps -> redirect uri benötigt 
- android: facebook stellt sdk mit login button und funktionalität bereit

---

# Hasttag suchen und folgen


## suchen

- maximal 30 einzigartige Hashtags während laufender 7-Tage Periode
- Access Token eines Nutzers mit Zugriffsrechten der verknüpften Facebook Seite
- gibt hashtag id zurück

## mit hashtag id suche nach recent Media

- nur öffentliche Bilder und Videos
- nur Posts innerhalb der letzten 24 Stunden vor Anfrage
- Antwort Array mit IG Media Objekten,  50 Einträge pro Seite, rest paginiert

- "Instagram Public Content Access" benötigt -> erst nach erfolgreicher App Review
- Zusätzlich Business verification erforderlich, evtl. müssen spezielle Verträge unterschrieben werden

### Zugriffslimits

200 Anfragen pro User und Pro Stunde
-> Bsp. 8 User = 200*8/Stunde = 1600/Stunde
egal welcher User wie viele Anfragen macht also z.B. 7 machen keine und einer 1600

---

# Posten

nur möglich über Android Intent der zur App verweist

### Formate

- Bilder: JPEG, GIF, PNG
- Videos: MKV, MP4

### Größe

- Bilder: 640x640 keine komprimierung, dennoch unterschiede im Bild
- Videos: min. 3 sekunden / max 100 sekunden

---

## Fazit

funktionalität in einer Bibliothek nicht möglich Aufgrund der Struktur (Facebook Appp, -Seite, ...)
und des nötigen App Review für eine bestimmte Verknüpfte Anwendung