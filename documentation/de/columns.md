# Spalten

Spalten sind das Herz von NoxGit — der Grund, warum ich die App
überhaupt gebaut habe. Statt dich durch getrennte Bildschirme zu
tippen, liegt dein GitHub-Alltag als Board vor dir: Du wischst
seitlich von Spalte zu Spalte und siehst immer, wo du gerade bist.
Hier erkläre ich dir Schritt für Schritt, wie du Spalten anlegst,
filterst und damit aufräumst.

## Welche Spalten es gibt

Du kannst Spalten dieser Typen anlegen:

- **Benachrichtigungen** — dein GitHub-Posteingang, zum Abarbeiten
  und Archivieren.
- **Aktivität** — was in deinem Umfeld passiert.
- **Issues & PRs** — Issues und Pull Requests, die dich betreffen.
- **Personen** — für Menschen, deren Arbeit du verfolgen willst.
- **Repos** — Repositories im Blick behalten.
- **Gespeichertes** — Einträge, die du dir für später weggelegt hast.
- **Archiv** — was du weggeräumt hast, aber nicht löschen wolltest.
- **Suchen** — deine gespeicherten Suchen als eigene Spalte.
- **Trending** — was gerade auf GitHub angesagt ist.

Nicht jeder Typ passt zu jedem Alltag, und das ist gewollt. Ich
selbst nutze wenige Spalten intensiv statt viele halb. Probiere aus,
was dir hilft, und wirf den Rest ohne schlechtes Gewissen wieder
raus — eine Spalte zu löschen löscht keine Daten auf GitHub.

## Eine Spalte anlegen, Schritt für Schritt

1. Gehe in den Spalten-Bereich und öffne die Spalten-Verwaltung
   (auch über **Einstellungen → Spalten** erreichbar).
2. Wähle **Neue Spalte** und dann den Typ, zum Beispiel
   Benachrichtigungen oder Issues & PRs.
3. Gib der Spalte einen Namen, der dir im Alltag etwas sagt. „Nur
   meine PRs" hilft dir mehr als „Spalte 3".
4. Stelle gleich die Filter ein, die diese Spalte ausmachen sollen
   (dazu unten mehr), oder übernimm erst einmal alles und schärfe
   später nach.
5. Speichere. Die Spalte erscheint in deinem Board; ihre Position
   kannst du in der Verwaltung ändern, sodass deine wichtigsten
   Spalten vorne liegen.

Wichtig und ehrlich: **Doppelte Spalten blockiert NoxGit.** Wenn es
dieselbe Spalte mit denselben Einstellungen schon gibt, legt die App
sie nicht ein zweites Mal an. Das hat mich beim Bauen erst genervt,
bis mir klar wurde: Zwei identische Spalten helfen niemandem, sie
schaffen nur Verwirrung darüber, welche man gerade abarbeitet.
Ändere stattdessen Typ, Ziel oder Filter, dann ist es eine
eigene Spalte mit eigenem Zweck. Name oder Farbe allein machen
keine neue Spalte.

## Filtern: die Sidebar

Jede Spalte hat ihre eigene Filter-Sidebar. Öffne sie in der Spalte,
und du siehst, was diese Spalte einschränkt:

- **Schnellfilter** wie **Heute**, **Woche**, **Nur meine** und
  **Mit Kommentar** — dort, wo sie für den Spaltentyp ehrlich
  möglich sind. Nicht jeder Schnellfilter ergibt bei jedem Typ Sinn,
  und statt dir einen Filter vorzugaukeln, der nichts tut, zeigt
  NoxGit ihn dann gar nicht erst an.
- **Repo- und Autor-Filter mit Autocomplete:** Tippe die ersten
  Buchstaben eines Repos oder einer Person, wähle den Vorschlag aus,
  und er wird als Chip in der Sidebar abgelegt. Chips kannst du
  einzeln wieder entfernen. Mehrere Chips wirken als **ODER**:
  Eine Spalte mit zwei Repo-Chips zeigt Einträge aus dem einen
  **oder** dem anderen Repo. So baust du dir zum Beispiel eine
  Spalte „Meine zwei Projekte" aus zwei Chips, ohne zwei getrennte
  Spalten pflegen zu müssen.

Mein Vorgehen: Erst breit anfangen, dann nach ein paar Tagen die
Chips setzen, die wirklich fehlen. Filter, die du aus einem
Bauchgefühl heraus setzt, verstecken sonst genau die Einträge, die
du gebraucht hättest.

## Wischen: gelesen und archivieren

In den Spalten räumst du per Wischgeste auf: Eine Richtung markiert
einen Eintrag als **gelesen**, die andere **archiviert** ihn. Welche
Richtung was tut, stellst du unter **Einstellungen → Wischen** ein —
getrennt einstellbar, weil jeder Daumen anders tickt. Mein Tipp:
Stelle es einmal bewusst ein und bleibe dann dabei. Nach ein paar
Tagen wischt du, ohne hinzusehen, und dein Posteingang wird
erstaunlich leer.

Archiviertes ist nicht weg: Es landet in der Archiv-Spalte und du
kannst es dort wiederfinden. Gespeichertes funktioniert ähnlich als
deine persönliche Merkliste für später.

## Papierkorb: löschen ohne Panik

Was du löschst, landet im **Papierkorb** — getrennt nach Kategorien,
die du als übersichtliches Raster (Grid) siehst, damit du nicht
durch einen gemischten Haufen wühlen musst. Aus dem Papierkorb
kannst du Einträge wiederherstellen, wenn du dich vertan hast.

Endgültig löschen geht auch, aber **immer nur mit Bestätigung**.
Das ist Absicht: Ein versehentlicher Tipp darf nichts unwiderruflich
vernichten. Nimm dir bei der Bestätigung den einen Moment und lies,
was da steht — genau dafür ist sie da.

## Meine ehrlichen Grenzen

Spalten zeigen dir, was GitHub hergibt; sie erfinden nichts dazu.
Manche Schnellfilter gibt es nur, wo sie ehrlich funktionieren, und
eine Spalte ist immer nur so aktuell wie die letzte
Synchronisation — dazu mehr in
[Benachrichtigungen](notifications.md). Wenn eine Spalte leer
bleibt, prüfe zuerst ihre Filter in der Sidebar: In neun von zehn
Fällen ist ein zu enger Chip der Grund, nicht die App.

[← Zurück zur Übersicht](README.md)
