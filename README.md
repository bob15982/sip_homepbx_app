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
- Anschlüsse (Trunks) kommen in späteren Versionen

## Sicherheit

Port 8088 (ARI) nie ins Internet freigeben. Nur das Heimnetz darf ihn erreichen.

Lizenz: Apache 2.0
