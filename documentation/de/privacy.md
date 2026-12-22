# Datenschutz

Datenschutz ist für mich kein Kleingedrucktes, sondern ein Grund,
warum NoxGit so gebaut ist, wie es ist. Hier steht in klaren Worten,
was auf deinem Gerät bleibt, was der kleine Anmelde-Broker tut und
was er ausdrücklich nicht tut. Die rechtsverbindlichen Texte
verlinke ich unten — dieses Kapitel ist die ehrliche Erklärung
dazu.

## Deine Daten bleiben auf deinem Gerät

NoxGit speichert deine Daten **lokal auf deinem Gerät**. Es gibt
kein NoxGit-Konto und keinen Server von mir, auf dem deine
GitHub-Inhalte landen. Dein Anmelde-Token liegt verschlüsselt im
**Android-Keystore** deines Geräts; auch Entwürfe aus dem Editor
bleiben lokal, bis du sie als Commit an GitHub schickst — und dann
gehen sie an GitHub, nicht an mich.

Das bedeutet auch ehrlich: Was nur lokal liegt, sichere ich nicht
für dich. Wechselst du das Handy, nimm deine wichtigen Entwürfe per
Commit mit, statt dich auf eine Cloud zu verlassen, die es hier
bewusst nicht gibt.

## Der Anmelde-Broker: klein und ehrlich

Für die Klick-Anmeldung braucht es einen kleinen Broker-Dienst, der
den Anmelde-Code mit GitHub austauscht, weil das OAuth-Geheimnis
nicht in der App stecken darf. Wichtig:

- Der Broker **speichert keine Tokens**. Dein Token geht an dein
  Gerät und bleibt dort im Keystore.
- Der Broker protokolliert nur **Methode, Pfad und Status** einer
  Anfrage — **keine IP-Adresse und keine Tokens**.

Mehr braucht er nicht, also bekommt er auch nicht mehr. Wie die
Anmeldung Schritt für Schritt läuft, steht in
[Anmelden](sign-in.md).

## Diagnose-Logs: nur lokal, nur von dir geteilt

Wenn etwas klemmt, helfen Diagnose-Logs bei der Fehlersuche. Diese
Logs liegen **höchstens lokal auf deinem Gerät**, enthalten
**keine Tokens** und werden **nur geteilt, wenn du sie selbst**
sendest — zum Beispiel an mich, wenn du einen Fehler meldest.
Nichts davon geht automatisch raus. Schau dir ein Log gern vorher
selbst an, bevor du es teilst; genau dafür ist es da.

## Benachrichtigungen ohne Push-Server

Auch das gehört hierher: NoxGit meldet sich lokal auf deinem Gerät
statt über einen Push-Server, der deine Aktivität mitlesen müsste.
Der Preis ist, dass Meldungen nicht in Echtzeit kommen — die
Synchronisation läuft im Hintergrund, mindestens alle 15 Minuten.
Warum ich mich so entschieden habe, steht in
[Benachrichtigungen](notifications.md).

## Die offiziellen Texte

- [Datenschutz](https://maralex.xyz/datenschutz)
- [Impressum](https://maralex.xyz/impressum)

Dort steht die verbindliche Fassung; dieses Kapitel ersetzt sie
nicht, sondern erklärt sie in meinen Worten.

## Fragen? Schreib mir

Wenn dir hier etwas unklar ist oder du mir nicht glaubst — gut so,
frag nach: noxgit@maralex.xyz oder als
[Issue auf GitHub](https://github.com/maralexofficial/noxgit/issues).
Vertrauen entsteht für mich nicht durch große Worte, sondern dadurch,
dass ich dir genau sage, was passiert, und du es prüfen kannst.

[← Zurück zur Übersicht](README.md)
