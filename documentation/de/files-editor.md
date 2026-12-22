# Dateien und Editor

Manchmal sitze ich nicht am Rechner, und trotzdem muss eine Datei
geändert werden: ein Tippfehler in der README, eine vergessene Zeile,
eine kleine Korrektur. Für genau diese Momente habe ich den
Dateien-Bereich mit Editor gebaut. Er ersetzt keine Entwicklungs-
umgebung — aber er rettet dir den Tag, wenn du unterwegs etwas
richten musst. Hier erkläre ich jede Aktion Schritt für Schritt.

## Deine Repos und der Branch

Der Dateien-Bereich zeigt **deine eigenen Repos**. Forks erkennst du
an einem **Fork-Badge**, damit du nie versehentlich im falschen Repo
arbeitest. Öffne ein Repo, und du siehst seine Dateien und Ordner.

Bevor du irgendetwas änderst, prüfe den **Branch**: Er steht im
Repo, und du kannst ihn dort wechseln. Alles, was du danach tust —
bearbeiten, anlegen, löschen — landet als Commit auf genau diesem
Branch. Mein ehrlicher Rat aus eigener Erfahrung: Der eine Blick auf
den Branch-Namen vor dem ersten Commit spart dir später das
Aufräumen auf dem falschen Branch.

## Code im Repo suchen

Über die Code-Suche findest du Stellen im Repo, ohne dich durch
jeden Ordner zu tippen: Suchbegriff eingeben, Treffer öffnen, fertig.
Ehrlich gesagt hat die Suche eine Grenze, die von GitHub kommt: Sie
findet nur **indizierte Dateien**. Was GitHub nicht indiziert hat,
taucht in der Suche nicht auf — die Datei kann trotzdem existieren.
Wenn du etwas nicht findest, schau also zusätzlich von Hand in den
Ordner, statt zu glauben, die Datei wäre weg.

## Eine Datei bearbeiten und committen

1. Öffne die Datei im Repo. Du siehst ihren Inhalt; bei Dateien über
   **1 MB** gibt es **keine Vorschau** — das schützt dein Gerät und
   dein Datenvolumen, heißt aber auch: Sehr große Dateien bearbeitest
   du besser am Rechner.
2. Tippe auf Bearbeiten und ändere den Text im Editor.
3. Während du schreibst, speichert NoxGit deinen Stand als
   **Entwurf lokal auf deinem Gerät**. Wirst du unterbrochen oder
   schließt du die App, ist deine Arbeit nicht weg — der Entwurf
   wartet auf dich.
4. Wenn du fertig bist, speicherst du mit einer Commit-Nachricht.
   Das erstellt einen **Commit auf dem gewählten Branch**. Schreib
   eine Nachricht, die dir in drei Wochen noch sagt, warum du das
   geändert hast; dein Zukunfts-Ich wird es dir danken.

Prüfe vor dem Commit kurz den Branch und die Datei — der Editor
macht es leicht, schnell zu sein, und schnell heißt manchmal auch
schnell daneben.

## Dateien anlegen, kopieren, verschieben, umbenennen, löschen

Alle Aktionen findest du an der Datei beziehungsweise im Ordner,
in dem du gerade bist:

- **Neu anlegen:** Wähle im gewünschten Ordner die Aktion zum
  Anlegen, gib den Dateinamen an (mit Pfad, wenn die Datei in einem
  Unterordner landen soll), schreibe den Inhalt im Editor und
  committe. Die neue Datei entsteht mit diesem einen Commit.
- **Kopieren:** Wähle an der Datei die Kopieren-Aktion und das Ziel.
  Die Kopie wird als neuer Inhalt committet; das Original bleibt
  unverändert.
- **Verschieben:** Wähle die Verschieben-Aktion und den Zielordner.
  NoxGit committet die Datei am neuen Ort und entfernt sie am alten
  — in einem Schritt, sodass nichts doppelt oder gar nicht existiert.
- **Umbenennen:** Wähle Umbenennen, gib den neuen Namen ein und
  bestätige. Auch das ist ein Commit auf dem gewählten Branch.
- **Löschen:** Wähle Löschen und bestätige. Die Datei wird per
  Commit entfernt. Überlege einen Moment, ob du sie wirklich nicht
  mehr brauchst — gelöscht ist auf GitHub zwar über die Historie
  auffindbar, aber umständlich.

Für jede dieser Aktionen gilt: **Eine Aktion, ein Commit.** So
bleibt deine Historie lesbar, statt dass ein Sammel-Commit alles
vermischt.

## Sammelaktionen (Bulk)

Wenn mehrere Dateien dasselbe Schicksal teilen, markierst du sie
und führst die Aktion für alle zusammen aus — zum Beispiel mehrere
Dateien auf einmal verschieben oder löschen. Auch hier gilt:
**Die Sammelaktion ist genau ein Commit**, nicht einer pro Datei.

Eine Sicherung habe ich beim **Sammel-Löschen** eingebaut: Du musst
den **Ordnernamen eingeben**, um zu bestätigen. Das klingt lästig
und soll es auch ein bisschen sein — wer viele Dateien auf einmal
löscht, soll einen bewussten Moment haben, in dem klar wird, in
welchem Ordner das passiert.

## Repo-Einstellungen

Zu jedem Repo gibt es die **Repo-Einstellungen** direkt in NoxGit,
damit du für die wichtigsten Handgriffe nicht in den Browser
wechseln musst. Öffne sie aus dem Repo heraus und ändere dort, was
du brauchst. Mein Rat: Ändere Einstellungen einzeln und schau dir
das Ergebnis an, statt fünf Dinge auf einmal umzustellen — wenn
danach etwas anders ist als erwartet, weißt du sofort, welche
Änderung es war.

## Ehrliche Grenzen

Der Editor ist für Korrekturen und kleine bis mittlere Änderungen
gedacht, nicht für stundenlange Arbeit an großen Dateien. Dateien
über 1 MB haben keine Vorschau, die Code-Suche sieht nur indizierte
Dateien, und Entwürfe liegen lokal auf deinem Gerät — sie sind
keine Sicherung in der Cloud. Wenn du ein neues Handy bekommst,
committe vorher, was dir wichtig ist. Für alles Größere bleibt der
Rechner der bessere Ort; NoxGit ist dein Werkzeug für unterwegs,
und darin ist es gut.

[← Zurück zur Übersicht](README.md)
