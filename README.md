# SIP HomePBX – Apps für Home Assistant

**DE:** Enthält die App "SIP HomePBX (Asterisk)", die Telefonanlage für die Integration [SIP HomePBX](https://github.com/bob15982/sip_homepbx). Status: frühes Grundgerüst (v0.1.0).

**EN:** Contains the "SIP HomePBX (Asterisk)" app, the phone system for the [SIP HomePBX](https://github.com/bob15982/sip_homepbx) integration. Status: early skeleton (v0.1.0).

## Installation

Einstellungen → Apps → App-Store → Menü (drei Punkte) → Repositories → `https://github.com/bob15982/sip_homepbx_app` hinzufügen.
Läuft nur auf Home Assistant OS und Supervised. Hinweis: Der Marketplace (HACS) installiert keine Apps, dieses Repo wird nur über den App-Store eingebunden.

## Was die App heute macht

- Startet Asterisk mit Host-Netzwerk (SIP auf Port 5060, RTP 10000–10100)
- Schaltet die Verwaltungsschnittstelle ARI an (Port 8088) mit Benutzer und starkem Passwort
- Ist kein Passwort in den Optionen gesetzt, wird eines erzeugt und in `credentials.env` im Konfig-Ordner der App abgelegt
- Nebenstellen: unter Konfiguration → `extensions` Nummer (z. B. 10), optional Name und Passwort eintragen. Ohne Passwort wird eines erzeugt und in `extension_passwords.env` im Konfig-Ordner der App abgelegt
- Meldet sich nach dem Start per Supervisor-Erkennung bei der Integration; HA bietet dann die Einrichtung ohne Passwort-Eingabe an
- Anschlüsse zum Amt: unter `trunks` Name (z. B. `dg`), Anbieter (`deutsche_glasfaser`, `telekom`, `vodafone`, `1und1`, `o2`, `sipgate`, `fritzbox` oder `generic` für alle anderen), Benutzer und Passwort eintragen. Bei den Vorlagen ist der Server schon bekannt, nur bei `generic` (und `vodafone`) trägst du die Adresse selbst ein. Im Protokoll steht beim Start, welche Zugangsdaten der Anbieter erwartet. Bei der Fritz!Box legst du vorher unter Telefonie → Telefoniegeräte ein "IP-Telefon" an (Benutzername und Passwort daraus). Eingehende Anrufe klingeln bei allen Nebenstellen, ausgehende laufen über den ersten Anschluss
- Wählen nach außen: Nummer mit 0 oder +49 am Anfang. Teure Nummern (0900, 0137, 0190), das Ausland und Notruf 110/112 sind gesperrt, bis du sie in der Integration SIP HomePBX freigibst (Schalter, ab 0.8.0)
- Rufumleitung: wird in Home Assistant eingestellt (Schalter, Zielnummer und Wartezeit bei der Integration SIP HomePBX). Die App liest den Stand aus der Anlage; ist nichts gesetzt, ist die Umleitung aus
- Fernwahl: Von einer freigegebenen Handynummer die Festnetznummer anrufen, PIN eingeben, Zielnummer wählen. Schalter, PIN und erlaubte Nummern stehen in der Integration SIP HomePBX (ab 0.7.0). Es gelten dieselben Sperren wie sonst.
- Weitere Anschluss-Typen kommen später

## Sicherheit

Port 8088 (ARI) nie ins Internet freigeben. Nur das Heimnetz darf ihn erreichen.

Lizenz: Apache 2.0
