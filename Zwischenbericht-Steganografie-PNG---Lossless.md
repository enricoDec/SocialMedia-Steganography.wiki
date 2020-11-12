# 1. Bildformate
Zu Beginn des Projekts habe ich mich auf das PNG-Format fokussiert. Da ein Bild dieses Formats verlustlos gespeichert wird, kleine Änderungen von Farben also erhalten bleiben, ist PNG nach wie vor ein guter Kandidat für die Steganografie.

Inzwischen können von unserer Implementation auch andere Bildformate unterstützt werden (Abschnitt 2.2), allerdings werde ich mich weiterhin auf Formate mit verlustloser Speicherung / Komprimierung konzentrieren, da ich die Bearbeitung von Formaten mit verlustbehafteter Speicherung für zu aufwändig halte, insbesondere im Hinblick auf die begrenzte Zeit dieses Projekts.

# 2. Bisheriges Vorgehen

## 2.1 Analyse / Versuch der Steganografie per ByteStream
PNGs sind in Abschnitte, sog. Chunks, aufgeteilt. Durch Einlesen der Bilddatei per InputStream kann man diese Chunks und ihre jeweiligen Header auswerten. Die Header der Chunks unterliegen einem bestimmten Standard, der unter anderem aussagt, ob der Chunk wichtig für die Bilddarstellung ist oder ignoriert werden kann.

Man kann einen ignorierten Chunk hinzufügen und in ihm verschlüsselt Nachrichten jeglicher Art unterbringen. Dies verändert das Bild in keiner Weise, ist bei genauerer Betrachtung der Datei jedoch sehr leicht zu entdecken.

Dieses Vorgehen habe ich daher verworfen.

## 2.2 BufferedImage in Java
Mit BufferedImage bietet Java eine eigene Repräsentation von Bildern an, die (bei erfüllten Randbedingungen) in unterschiedliche Bildformate exportiert werden kann. Durch die Benutzung von BufferedImage wird uns die De- und Enkodierung der Formate abgenommen, die Werte einzelner Pixel können leicht abgefragt und gesetzt werden.

## 2.3 Entwicklung eines Algorithmus' zur Steganografie
Bei der Recherche bestehender Algorithmen zur Steganografie von Bildern besteht der am Häufigsten verwendete Ansatz darin, die Nachricht im niederwertigsten Bit jedes Farbkanals eines Pixels zu verschlüsseln. Das größte Problem bei dieser Methode ist die statistische Auffälligkeit der veränderten Pixel (z.B. häufiges Vorkommen gerader Zahlen in den Farbkanälen, Vielfalt eines bestimmten Farbkanals).

Zur Lösung dieses Problems wollte ich den Informationsgehalt je Pixel reduzieren und gleichzeitig dafür sorgen, dass die Änderung der Pixelfarbe gering und möglichst zufällig ist. So sollte es statistisch schwierig sein, repetetive Muster zu finden.

Der entwickelte Lösungsansatz ist hier [LINK] zu finden. Erste Analysen mit Drittsoftware ergaben bei den hiermit manipulierten Bildern keine Auffälligkeiten.

## 2.4 Verteilung der Information im Trägerbild
Sollte einem Angreifer ein manipuliertes Bild sowie der verwendete Algorithmus bekannt sein, könnte er die verschlüsselte Information relativ einfach auslesen, beginnend mit dem ersten Pixel (links oben).

Durch pseudozufällige Verteilung der verschlüsselten Information im Trägerbild anhand eines *Seeds* kann man dieses Vorgehen erheblich erschweren. Ohne den korrekten Seed ist die Reihenfolge der verschlüsselten Bits nicht feststellbar.

Außerdem sind die zur Verschlüsselung genutzten Pixel so gleichmäßig über das Bild verteilt, wodurch die Manipulation statistisch weniger auffällig ist.

Umgesetzt haben wir dies mit der Methode Collections.shuffle(), der ein Objekt der Klasse Random mit gesetztem Seed übergeben wurde. Dies wird von einer vorsortierenden Klasse übernommen, die dem Verschlüsselungsalgorithmus die zu verwendenden Pixel ähnlich einem Iterator anbietet. Diese Klasse kann, solange sie ein bestimmtes Interface implementiert, problemlos weitere (Aus-)Sortierungen vornehmen, um Verbesserungen (Abschnitt 3.4) unkompliziert umsetzen zu können.

# 3. Weiteres Vorgehen

## 3.1 Bilder mit 8-Bit Farbtiefe
Die aktuelle Implementation des Algorithmus' arbeitet ausschließlich mit einer Farbtiefe von 32 Bit. Ein Bild mit einer Farbtiefe von 8 Bit wird von dem Algorithmus nicht verändert. Ich muss mich also noch mit der Repräsentation solcher Bilder in BufferedImage beschäftigen und die Entscheidung fällen, sie zukünftig zu unterstützen oder abzulehnen.

## 3.2 Verwendung eines Headers
Um sicherzugehen, dass ein zu entschlüsselndes Bild tatsächlich (korrekt formatierte) Informationen enthält, sollte ein fester Header mitverschlüsselt werden, der auch Auskunft über die Anzahl der zu lesenden Bytes bereitstellt. Für die Kennzeichnung und Länge sollte jeweils ein Integer ausreichend sein.

## 3.3 Integration in das Projekt
Die bisher implementierten Klassen implementieren nicht das vereinbarte Interface zur Integration in die Bibliothek. Hierfür muss ich noch eine steuernde Klasse entwickeln.

## 3.4 Verbesserungen am Algorithmus
Diverse Verbesserungen am entwickelten Algorithmus sind noch denkbar, beispielsweise sollten einfarbige Flächen (besonders vollständig durchsichtige) nur an ihren Rändern manipuliert werden, um den Algorithmus gegenüber bestimmten optischen steganalytischen Verfahren robuster zu machen. Da dies rechnerisch einigermaßen aufwändig ist, sollte darüber nachgedacht werden, solche Verbesserungen im Programm nur optional anzubieten.

## 3.5 Algorithmus besser beschreiben
Die bisherige Beschreibung des Algorithmus' ist lediglich ein Entwurf und enthält z.B. noch keine Kennziffern der Steganalyse. Die Beschreibung sollte also vervollständigt werden.

# 4. Bemerkungen

## 4.1 Verknüpfung mit Kryptographie / Header-Problematik
Um der Möglichkeit, dass ein Angreifer trotz der Vorsichtsmaßnahmen die Informationen aus einem Bild extrahieren kann, sinnvoll zu begegnen, sollte die Information kryptografisch verschlüsselt werden. Die Frage ist, ob der in 3.2 angesprochene Header mitverschlüsselt werden sollte.

### 4.1.1 Header verschlüsseln 
Da die Kryptografie nicht in den Algorithmus integriert wird, muss der Header von außen gegeben werden, daher kann hier kein *fester*, vorgegebener Header verwendet werden. Der Verwender der Bibliothek müsste also selbst Maßnahmen zur Kennzeichnung ergreifen, sowie die Länge der zu entschlüsselnden Bytes angeben.

### 4.1.2 Header nicht verschlüsseln
Wenn einem Angreifer Header, Algorithmus und Trägerbild bekannt sind, muss er zur Entschlüsselung der Informationen "nur" alle möglichen Seeds (Datentyp Long; $2^{64}$ Möglichkeiten) durchgehen. Sobald er den korrekten Header auslesen kann, ist der Rest der Information auch in der richtigen Reihenfolge.

### 4.1.3 Mögliche Lösung: Standard-Header nur optional
Man könnte dem Verwender der Bibliothek die Entscheidung überlassen, einen Standard-Header zu verwenden oder die benötigten Meta-Informationen selbst zu verwalten. Dies verkompliziert allerdings das Interface und muss daher durchdacht werden.

## 4.2 Dateigröße (zu 3.4 und 3.5)
Trägerbilder werden durch die Verschlüsselung teilweise erheblich aufgebläht. Die Verschlüsselung von 10 Bytes kann eine Bilddatei von 1.279.547 Bytes (Original) auf 1.328.113 Bytes (verschlüsselt), also um 48.566 Bytes (3,8%) vergrößern. Der Verlauf der Vergrößerung der Datei bei Verschlüsselung einer steigenden Anzahl von Bytes sollte untersucht werden. Außerdem sollten Gegenmaßnahmen gefunden werden, da die Dateigröße besonders im Hinblick auf soziale Netzwerke eine wichtige Rolle spielt.