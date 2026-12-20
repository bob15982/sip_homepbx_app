# Änderungen

## 0.6.2
- Behoben: Nach dem Auflegen lief der Ablauf für eingehende Anrufe ein zweites Mal an (Rufumleitung und Klingeln ohne Anruf). Das Auflegen wird jetzt eigens behandelt.

## 0.6.1
- Die veralteten Optionen `forward_number` und `forward_after` sind entfernt.

## 0.6.0
- Die Rufumleitung wird jetzt in Home Assistant geschaltet (Integration SIP HomePBX 0.6.0 nötig). Die Anlage übernimmt Schalter, Zielnummer und Wartezeit von dort.
- Die Optionen `forward_number` und `forward_after` in der App sind veraltet und ohne Wirkung.

## 0.5.2
- Nur Änderungsprotokoll ergänzt.

## 0.5.1
- Alle Einstellungen haben jetzt Namen und Erklärungen (Deutsch und Englisch).

## 0.5.0
- Neu: Rufumleitung. `forward_number` (Zielnummer) und `forward_after` (Wartezeit in Sekunden, 1 bis 300).

## 0.4.3
- Anmeldung beim Anbieter unter der Rufnummer, Passwortprüfung unter dem Benutzernamen (behebt "401 Unauthorized" bei der Deutschen Glasfaser).

## 0.4.2
- Neue Option `sip_debug`: schreibt das SIP-Protokoll ins App-Protokoll.

## 0.4.1
- Strichpunkt im Passwort wird richtig behandelt.
- Protokoll zeigt Anschlussdaten (ohne Passwort).
