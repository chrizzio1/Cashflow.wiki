## Arbeit mit Branches
*TODO:  Git-Workflow, Feature-branches, develop-branch, deployment, qs und so weiter und so fort...*

## Pull-Requests (PR)
Nachfolgend ist ein grober Leitfaden für den Workflow mit Pull-Requests und Code-Reviews aufgeführt.

### Labels
Für die Verwendung von Labels gibt es folgende Richtlinien: 
1. Für jeden Pull-Request wählt man mindestens eines der drei folgenden Labels aus:

* bug 
* enhancement
* new feature

Diese Labels beschreiben die Art der Codeänderungen. 

2. Zuweisungen 
Um zu signalisieren, ob der vorliegende PR von jemandem reviewt werden soll, sind die drei Flags `refactored`,`revision required`, und `on hold` zu verwenden. 

Wenn ich einen PR stelle und dieser meiner Meinung nach reviewt werden kann, dann setze ich den Flag `refactored` und wähle einen entsprechenden Assignee. Dieser sieht dann in der Übersicht, dass er den ihm zugewiesenen PR durchschauen ggf. kommentieren soll. 

Sollte es beim Review zu Anmerkungen, Änderungen oder Ähnlichem kommen, wird dies bitte direkt im Reiter *changes* kommentiert. Nachdem man alles Nötige kommentiert hat, entfernt der Reviewer den Flag `refactored`und setzt stattdessen den Flag `revision required`. Dann assigned er den PR an den ursprünglichen Verantwortlichen. Dieser weiß nun, dass es Kommentare zu seinem Code gibt und man dort ggf. nochmal nachbessern muss.

`on hold` zeigt den collaborators, dass der PR noch nicht bereit für das Review ist, weil man aktuell noch daran arbeitet, oder noch auf etwas wartet. 

---
**Verbesserungsvorschläge sind gerne gesehen! :+1:**