# Willkommen zum Untis-Phasierungs Wiki!

Hier findest du Informationen rund um die App und ihre Funktionsweise!
<br>
<br>
___
<br>

# Installation

Aktuell befindet sich die App in der Alpha Version und es wurde ein erster Pre-Release zum Testen herausgegeben.
Den Release findest du [hier](https://github.com/floodoo/untis_phasierung/releases)

Wenn ein erster stabiler Build herausgegeben wird, wirst du die App aus dem App Store / Playstore herunterladen können.

Den Test Release kann man aktuell auf Android (.apk) und Mac OS (.dmg) Geräten testen.

## Android Installation
Nach dem Download der APK, kannst du sie öffnen.
Es öffnet sich automatisch ein Installer der die App installiert. Es kann sein, dass du es erst in den Einstellungen
erlauben musst, Apps aus unbekannten Quellen zu installieren, da sie nicht aus dem Playstore stammt.

## Mac OS Installation
Nach dem Download der dmg führst du diese erstmal aus. Es wird sich ein Fenster öffnen, indem du die App in den Applications Ordner schieben kannst. Nachdem dies gemacht wurde, kannst du entweder in den Applications Ordner gehen und die App dort ausführen oder die App über Spotlight suchen. 

## Windows Installation
Nach dem Download der `untis_phasierung_installer.exe` Datei führst du sie aus. Es kann sein dass der Virenschutz anschlägt, da diese Datei nicht bekannt ist.

Die Zip Datei kannst du direkt extrahieren. Eine ausführbare .exe Datei ist im extrahierten Ordner enthalten. Natürlich kannst du auch eine Desktopverknüpfung erstellen.
<br>
<br>
___
<br>

# Login
Nach dem ersten Starten der App erscheint ein Login Fenster welches dich auffordert deine Benutzerdaten einzugeben.

<p align="center">
<img src="https://github.com/floodoo/untis_phasierung/blob/main/assets/images/wiki/login.jpg" alt="Login Screen" width="300" height="300">
</div>

Die ein zugebenen Benutzerdaten sind identisch mit denen in WebUntus oder der Untis App.
Wenn du diese nicht kennst, ist es dir nicht möglich die App zu nutzen.<br>
Nach einmaligen erfolgreichen einloggen wirst du beim nächsten Starten der App automatisch angemeldet bis zu dich manuell ausloggst.

## Benutzername
Der Benutzername ist der Name deines WebUntis Konto unter der Domäne "hepta.webuntis.com".
Üblicherweise setzt sich der Benutzername aus den ersten 3 Buchstaben des Nachnames und den ersten zwei des Vornahmens zusammen.
Hinzu kommt der Bereich und der Jahrgang getrennt mit einem "." vom Vor und Nachnamen.<br>
### Beispiel: 
Max Mustermann, bsfi 21<br>
-> Benutzername: musma.bsfi21

## Passwort
Das Passwort deines Untis Kontos. Hier kann ich dir leider nicht weiterhelfen.
<br>
<br>
___
<br>

# WebUntis API

## DATEN!!!
Um die App richtig zum laufen zu bringen - das heißt einen Stundenplan abfragen, Vertretungstexte, Ausfall anzuzeigen, Ferien etc. - benötigt man gewisse Daten die man über eine vorhandene API von Untis abfragen kann.

Nach anfrage stellt Untis offiziell keine Dokumentation zur API zur Verfügung.
Folgende punkte führten aber dazu, dass es doch möglich war die Daten vom Untis Server heraus zu kitzeln:
* Man benötigt keinen API Schlüssel! Alle Daten sind "Anonym"  abrufbar (Einige benötigen jedoch einen Login vom User - ist ja klar)
* Zwar Sperrlich, aber es gab schon ein paar andere Projekte auf GitHub an denen sich man orientieren konnte. Z.B. [hier](https://github.com/SchoolUtils/WebUntis)
* Webscraping Skills

## Protokolle
Die App benutzt insgesamt zwei verschiedene Varianten API anfragen zu stellen:
* JSON RPC 2.0 -> [Ausführliche/Offizielle Dokumentation](https://www.jsonrpc.org/specification)
* Einfacher HTTP Client

Beide Methoden sind in einem Weiteren Kapitel beschrieben
Alle lassen sich mit einem einfachen HTTP socket zu realisieren.

In diesem Kapitel wird erläutert, wie man die API nutzen kann um einfache bis komplexere Abfragen zu stellen.
Anzumerken ist auch dass durch die mangelnde Dokumentation diese "Ersatz Dokumentation" keineswegs als vollständig zu betrachten ist.
