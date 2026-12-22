# Hilfe und Probleme

Es tut mir leid, wenn du dieses Kapitel brauchst — aber gut, dass du
hier bist statt dich allein zu ärgern. Ich sammle hier die Fälle,
die am häufigsten vorkommen, mit den Schritten, die ich selbst
zuerst versuchen würde. Wenn nichts davon hilft, schreib mir: Am
Ende steht, wie du mich erreichst und was mir bei deiner Meldung am
meisten hilft.

## Die Anmeldung klappt nicht

1. Starte die Anmeldung erneut und schließe die Bestätigung bei
   GitHub im Browser vollständig ab, bevor du zur App zurückkehrst.
2. Bleibt der Browser hängen, schließe den Tab und versuche es noch
   einmal aus NoxGit heraus.
3. Geht gar nichts, nutze vorübergehend den Token als Rückfallweg
   in den Einstellungen — erklärt in [Anmelden](sign-in.md) — und
   melde mir den Fehler, damit ich den Klick-Weg reparieren kann.

Gut zu wissen: NoxGit löscht deine Sitzung nie automatisch. Wenn du
plötzlich abgemeldet bist, war es nicht die App, die „aufgeräumt"
hat — melde dich neu an und sag mir Bescheid, wenn es wiederkommt.

## Eine Spalte bleibt leer oder zeigt zu wenig

Prüfe zuerst die Filter-Sidebar dieser Spalte: Ein zu enger
Schnellfilter oder ein Repo- beziehungsweise Autor-Chip ist in den
meisten Fällen der Grund. Entferne die Chips testweise und schaue,
ob die Einträge wiederkommen. Details zu Filtern stehen in
[Spalten](columns.md). Und denke daran: Doppelte Spalten blockiert
NoxGit — wenn sich eine Spalte nicht anlegen lässt, gibt es sie mit
diesen Einstellungen wahrscheinlich schon.

## Benachrichtigungen kommen nicht oder zu spät

- Prüfe unter **Einstellungen → Benachrichtigungen**, ob der globale
  Schalter an ist und deine Spalte nicht auf „Aus" steht.
- Schau auf die Ruhezeiten und die Repo- und Event-Filter — sie
  gelten global und halten Meldungen zurück, die du vielleicht
  erwartest.
- Denke an die ehrliche Grenze: Es gibt keinen Push-Server, die
  Hintergrund-Synchronisation läuft frühestens alle 15 Minuten.
  „Zu spät" ist manchmal einfach dieses Intervall. Manuelles
  Aktualisieren in der App löst bewusst keine Hintergrundmeldung
  aus. Mehr dazu in [Benachrichtigungen](notifications.md).

## Im Editor fehlt etwas

- **Keine Vorschau:** Dateien über 1 MB zeigt NoxGit nicht als
  Vorschau an. Das ist eine bewusste Grenze, kein Fehler.
- **Code-Suche findet nichts:** Die Suche sieht nur von GitHub
  indizierte Dateien. Schau zusätzlich von Hand im Ordner nach.
- **Entwurf gesucht:** Entwürfe liegen lokal auf deinem Gerät. Auf
  einem neuen Handy sind sie nicht da — committe Wichtiges, bevor
  du wechselst. Alles zum Editor steht in
  [Dateien und Editor](files-editor.md).

## Das Update wird nicht gefunden oder installiert nicht

Wird kein Update gefunden, gibt es in deinem Kanal (Stable oder Dev)
vermutlich noch keine neuere Version. Prüfe unter
**Einstellungen → Über NoxGit**, welcher Kanal eingestellt ist.
Verweigert Android die Installation, fehlt meist die einmalige
Installations-Erlaubnis für NoxGit. Und wenn die SHA-256-Prüfsumme
nicht stimmt, installiert die App aus Sicherheitsgründen nicht —
lade die Datei dann erneut herunter, am besten direkt von der
[Latest-Seite](https://github.com/maralexofficial/noxgit/releases/latest).
Mehr in [Updates](updates.md).

## So meldest du mir einen Fehler

Schreib an **noxgit@maralex.xyz** oder öffne ein
[Issue auf GitHub](https://github.com/maralexofficial/noxgit/issues).
Am meisten hilft mir:

- Was hast du getan, was hast du erwartet, was ist passiert?
- Deine NoxGit-Version aus **Einstellungen → Über NoxGit**.
- Wenn du magst: das Diagnose-Log. Es liegt nur lokal auf deinem
  Gerät, enthält keine Tokens und geht nur raus, wenn du es selbst
  teilst — siehe [Datenschutz](privacy.md).

Danke fürs Melden. Jede ehrliche Fehlermeldung macht NoxGit besser —
auch für dich.

[← Zurück zur Übersicht](README.md)
