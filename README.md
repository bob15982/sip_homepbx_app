# SIP HomePBX – Apps für Home Assistant

**DE:** Enthält die App "SIP HomePBX (Asterisk)", die Telefonanlage für die Integration [SIP HomePBX](https://github.com/bob15982/sip_homepbx).

**EN:** Contains the "SIP HomePBX (Asterisk)" app, the phone system for the [SIP HomePBX](https://github.com/bob15982/sip_homepbx) integration.

## Installation

Einstellungen → Apps → App-Store → Menü (drei Punkte) → Repositories → `https://github.com/bob15982/sip_homepbx_app` hinzufügen.
Läuft nur auf Home Assistant OS und Supervised. Hinweis: Der Marketplace (HACS) installiert keine Apps, dieses Repo wird nur über den App-Store eingebunden.

## Einrichten

Die App braucht keine Einstellungen von Hand. Installieren, starten, dann in Home Assistant die Integration einrichten. Anschluss, Nebenstellen und alles andere stellst du dort ein, siehe [Anleitung](https://github.com/bob15982/sip_homepbx/blob/main/docs/ANLEITUNG.md).

## Was die App macht

- Startet Asterisk im Host-Netzwerk (SIP auf Port 5060, RTP 10000 bis 10100, Verwaltung ARI auf Port 8088)
- Erzeugt fehlende Passwörter selbst und legt sie im Konfig-Ordner der App ab
- Kurzwahlen: `*80` Durchsage, `*99` Ansage für den Anrufbeantworter aufnehmen, `*98` anhören
- Teure Nummern, Ausland und Notruf 110/112 sind gesperrt, bis du sie in der Integration freigibst

## Sicherheit

Port 8088 (ARI) und 5060 (SIP) nie ins Internet freigeben. Nur das Heimnetz darf ihn erreichen.

Lizenz: Apache 2.0
