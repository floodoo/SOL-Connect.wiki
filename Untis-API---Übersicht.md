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