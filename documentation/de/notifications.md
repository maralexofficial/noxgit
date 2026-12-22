# Benachrichtigungen

Ich sage es gleich ehrlich, weil es mir wichtig ist: NoxGit hat
**keinen Push-Server**. Es gibt keinen Dienst von mir, der deine
GitHub-Aktivität mitliest und dir Meldungen schickt. Stattdessen
synchronisiert die App im Hintergrund auf deinem Gerät und meldet
dir neue Einträge **lokal**. Das ist datenschutzfreundlicher — und
es bedeutet, dass Meldungen nicht in derselben Sekunde kommen wie
bei einem echten Push. Diese Abwägung habe ich bewusst so getroffen.

## Wie es funktioniert

NoxGit prüft in einem einstellbaren Intervall im Hintergrund, ob es
Neues gibt. Das **Minimum sind 15 Minuten** — das ist eine Vorgabe
von Android für Hintergrundarbeit, keine Willkür von mir. Kürzer
geht es technisch nicht, und ich verspreche dir hier nichts, was
Android nicht hergibt. Findet die Synchronisation neue Einträge, die
zu deinen Einstellungen passen, meldet sich NoxGit lokal auf deinem
Gerät.

Wichtig zu verstehen: Wenn du die App **manuell** öffnest und
aktualisierst, gibt es dafür **keine Hintergrundmeldung** — du
schaust ja schon hin. Meldungen sind für die Zeit gedacht, in der
du gerade nicht in der App bist.

## Schritt für Schritt einstellen

Alles rund um Meldungen findest du unter
**Einstellungen → Benachrichtigungen**:

1. **Global ein- oder ausschalten:** Der Hauptschalter entscheidet,
   ob NoxGit sich überhaupt im Hintergrund melden darf. Aus heißt
   aus — dann siehst du Neues nur, wenn du die App öffnest.
2. **Pro Spalte feinjustieren:** Für jede Spalte wählst du
   **Global** (es gilt die globale Einstellung), **Immer an** (diese
   Spalte meldet sich auch dann, wenn global Ruhe herrscht) oder
   **Aus** (diese Spalte meldet sich nie). So kann deine
   Benachrichtigungs-Spalte laut sein, während Trending stumm
   bleibt.
3. **Repo- und Event-Filter (global):** Lege fest, welche Repos und
   welche Ereignistypen überhaupt eine Meldung auslösen dürfen.
   Diese Filter gelten global, nicht pro Spalte — ehrlich gesagt,
   weil es sonst schnell unübersichtlich würde, wer warum gemeldet
   hat.
4. **Ruhezeiten (global):** Stelle die Zeiten ein, in denen NoxGit
   dich nicht stören soll, zum Beispiel nachts. Auch die Ruhezeiten
   gelten global für die ganze App.

Mein eigenes Setup als Anregung: Global an, Benachrichtigungen auf
„Immer an", alles andere auf „Global" oder „Aus", Ruhezeiten über
Nacht. Damit meldet sich die App nur, wenn es wirklich mich betrifft.

## Tipps, damit es nicht nervt

- Fange **leise** an und schalte gezielt lauter, was dir fehlt. Eine
  App, die zu oft meldet, wird stumm geschaltet und hilft dann gar
  nicht mehr.
- Prüfe nach den ersten Tagen, welche Meldungen du wirklich geöffnet
  hast. Der Rest darf in den Repo- und Event-Filtern raus.
- Denke an die 15 Minuten: Wenn du auf eine dringende Antwort
  wartest, öffne die App und aktualisiere manuell, statt auf die
  Hintergrundmeldung zu starren.

## Ehrliche Grenzen

Ohne Push-Server heißt auch: Ist dein Gerät aus, im Flugmodus oder
Android drosselt Hintergrundarbeit stark, kommt die Meldung später
oder erst beim nächsten Öffnen. Das ist der Preis dafür, dass deine
Daten nicht über meinen Server laufen — für mich ist er es wert,
aber du sollst ihn kennen. Mehr zum Hintergrund steht in
[Datenschutz](privacy.md), und wenn Meldungen gar nicht kommen,
hilft [Hilfe und Probleme](troubleshooting.md).

[← Zurück zur Übersicht](README.md)
