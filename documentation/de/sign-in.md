# Anmelden

Die Anmeldung war mir besonders wichtig, weil ich selbst keine Lust
auf Codes zum Abtippen oder auf Passwörter in fremden Apps habe.
Deshalb gilt bei NoxGit: Du meldest dich per Klick direkt bei GitHub
an — dein GitHub-Passwort gibst du nur bei GitHub selbst ein, nie in
NoxGit.

## Anmelden per Klick (der normale Weg)

1. Öffne NoxGit und tippe auf die Anmeldung mit GitHub.
2. Dein Browser öffnet sich mit der offiziellen GitHub-Seite. Melde
   dich dort an, falls du es noch nicht bist, und bestätige, dass
   NoxGit auf dein Konto zugreifen darf.
3. Danach geht es automatisch zurück in die App. Fertig — kein Code,
   den du irgendwo eintippen musst.

Hinter den Kulissen hilft ein kleiner Broker-Dienst nur beim
Austausch des Anmelde-Codes mit GitHub. Das ist nötig, weil das
OAuth-Geheimnis nicht in einer App stecken darf, die jeder
herunterladen kann. Wichtig für dich: **Der Broker speichert keine
Tokens.** Dein Token landet verschlüsselt im Android-Keystore auf
deinem Gerät und bleibt dort. Was der Broker genau protokolliert —
und was nicht — steht ehrlich in [Datenschutz](privacy.md).

## Der Rückfallweg: eigener Token

Wenn die Browser-Anmeldung bei dir aus irgendeinem Grund nicht
funktioniert oder du es schlicht lieber selbst in der Hand hast,
kannst du in den Einstellungen einen eigenen GitHub-Token
hinterlegen. Das ist der Rückfallweg, nicht der Normalfall — für die
meisten ist die Klick-Anmeldung bequemer und sicherer, weil du dich
um nichts kümmern musst.

Wenn du den Token-Weg nutzt, behandle den Token wie ein Passwort:
Gib ihn niemandem weiter und lösche ihn bei GitHub, wenn du ihn
nicht mehr brauchst. Auch ein selbst hinterlegter Token wird in
NoxGit verschlüsselt im Android-Keystore deines Geräts gespeichert.

## Deine Sitzung bleibt deine

Ein Punkt, auf den ich bestanden habe: **NoxGit löscht deine
Sitzung nie automatisch.** Du wirst nicht irgendwann überrascht
ausgeloggt, nur weil die App meint, es wäre Zeit. Abgemeldet wirst
du nur, wenn du dich selbst abmeldest. Das klingt nach einer
Kleinigkeit, aber mich hat genau dieses Verhalten in anderen Apps
immer genervt — also macht NoxGit es anders.

Umgekehrt heißt das auch: Wenn du dein Handy weitergibst oder
verkaufst, melde dich vorher selbst ab und lösche die App. Deine
Sitzung wartet sonst geduldig auf dem Gerät.

## Wenn die Anmeldung klemmt

- **Der Browser öffnet sich nicht oder bleibt hängen:** Schließe den
  Tab, kehre zu NoxGit zurück und starte die Anmeldung noch einmal.
  Meist war es nur ein verschluckter Schritt.
- **GitHub lehnt ab oder die Rückkehr in die App klappt nicht:**
  Versuche es erneut und achte darauf, die Bestätigung bei GitHub
  vollständig abzuschließen, bevor du die App wechselst.
- **Gar nichts geht:** Nutze vorübergehend den Token als
  Rückfallweg und schreib mir an noxgit@maralex.xyz, was passiert
  ist. Solche Meldungen helfen mir, den Anmeldeweg robuster zu
  machen.

Mehr Fälle sammle ich in [Hilfe und Probleme](troubleshooting.md).

[← Zurück zur Übersicht](README.md)
