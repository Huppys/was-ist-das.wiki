Das Tagebuch fasst einige persönliche Überlegungen zusammen und ermöglicht einen chronologischen Rückblick.

#### 2017-11-04
Ich habe das Repository angelegt und die Readme befüllt. Ich habe das Wiki angelegt und mit den ersten Seiten befüllt, die noch deutliche Erweiterungen und Ergänzungen brauchen werden. Die Readme wird ebenso noch Ergänzungen erfahren, sobald Entscheidungen getroffen wurden. Bisher läuft alles nach Plan 👍 

#### 2017-11-05
Da ich, innerhalb dieses Projekts, keinen Schwerpunkt auf Grafikdesign legen möchte, werde ich mich von vorhandenen Applikationen inspirieren lassen. Ein Beispiel ist [🎮 What Game is it?](https://play.google.com/store/apps/details?id=com.twinclick.whatgameisit) des Entwicklers [Twin/Click](https://play.google.com/store/apps/developer?id=Twin/Click). 

#### 2017-11-06 
Gestern gab es keine Commits, da ich die Applikation erst auf dem Papier in seine Bestandteile zerlegt habe. Ich bin alle Views durchgegangen und habe die späteren Funktionen definiert, die von einzelnen Komponenten der View erfüllt werden sollen. Daraus werde ich als nächstes das Datenmodell für die Applikation, die das Frontend darstellen wird, ableiten. Ich bin gespannt, ob sich die Datenstruktur im Backend entsprechend sinnvoll abbilden lassen wird.  
Mir sind bei der Definition der View-Struktur mehrere Möglichkeiten für Features aufgefallen, wie z.B.:
* Benutzerprofile/Personalisierung: es können mehrere Spiel-Profile angelegt werden, sodass theoretisch mehrere Spieler an einem Gerät zu unterschiedlichen Zeiten spielen können, ohne den Fortschritt anderer Spieler zu überschreiben.
* i18n: Ich werde überprüfen, ob sich ein machbarer Workflow etablieren lässt, der es mir ermöglicht, Mehrsprachigkeit automatisiert umzusetzen. Das würde die Applikation für mehrere Länder - potenziell Märkte - zugänglich machen.
* Mehrspieler: Ich kann mir auch einen Mehrspielermodus vorstellen. Das würde natürlich eine Mehrspieler-Lobby für das Matchmaking, asynchrone Kommunikation für den Spielverlauf, möglicherweise einen einfachen Bot und Leaderboards implizieren. 
* Monetarisierung: Im Prinzip bei jedem Projekt ein Thema, das jedoch in diesem Projekt hinten angestellt wird.
* Virtual function Bus
* Bussystem als Application Core
* Bindings

Ich werde einen Plan für kommende Features anlegen, der lostet, welche Features an welcher Stelle hinzukommen können. Ich werde erstmal mit einer Basisversion der Applikation starten.