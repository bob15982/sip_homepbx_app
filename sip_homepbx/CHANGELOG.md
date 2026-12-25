# Änderungen

## 0.17.0
- Neu: Tippen mehrere Personen auf die Meldung, klingelt es jetzt auf bis zu vier Handys gleichzeitig. Wer zuerst annimmt, bekommt den Anruf.
- Neu: Wer beim Annehmen die Seite versehentlich schließt und wieder öffnet, bekommt den laufenden Anruf noch einmal.
- Neu: Gesperrte Ziele (Ausland, teure Nummern, Notruf) meldet die App an die Integration ab 0.32.0. Sie stehen dann mit dem Grund in der Anrufliste.

## 0.16.1
- Behoben: Beim Annehmen per Benachrichtigung bekommt jetzt immer die geöffnete Seite den Anruf, nicht ein anderes offenes Dashboard.
- Neu: Anrufbeantworter und Rufumleitung warten bis zu 25 Sekunden länger, wenn die Seite zum Annehmen offen ist.
- Neu: Der Ton im Browser kann auch über IPv6 laufen. Das kann unterwegs das VPN ersparen, wenn Heimnetz und Mobilfunk IPv6 haben.
- Behoben: Warnung "Unable to open beep" beim Anrufbeantworter.

## 0.16.0
- Neu: Annehmen per Benachrichtigung für die Integration ab 0.30.0. Browser, die sich erst während des Klingelns anmelden, bekommen den laufenden Anruf. Ist kein Telefon erreichbar, klingelt es beim Anrufer so lange weiter.

## 0.15.0
- Neu: Telefonieren im Browser für die Integration ab 0.29.0. Eine eingebaute Nebenstelle "Dashboard" (70, oder die nächste freie Nummer) nimmt Browser über Home Assistant an. Der Ton ist verschlüsselt. Ihr Passwort wird bei jedem Start neu erzeugt.
- Sicherheit: Im SIP-Protokoll stehen keine Wählplan-Schritte und Variablen mehr, weil sie die PIN der Fernwahl zeigen konnten.

## 0.14.0
- Neu: Durchsage. *80 wählen und sprechen: Alle anderen erreichbaren Nebenstellen klingeln. Telefone, die das unterstützen, nehmen von selbst ab. "Nicht stören" wird beachtet.
- Neu: Türklingel-Anruf für die Integration ab 0.26.0. Alle gewählten Nebenstellen klingeln, wer abnimmt, hört die Ansage und kann eine Ziffer drücken (zum Beispiel zum Öffnen der Tür).
- Neu: Ansagen aus Home Assistant klingeln auf allen Geräten einer Nebenstelle.
- Neu: Die Integration erkennt die Version der App und meldet, wenn ein Update nötig ist.
- Robuster: Die Töne bei PIN-Abfrage, Wählen (Fernwahl) und Türklingel liegen jetzt als Dateien bei. Damit hängt die Eingabe nicht mehr von der Asterisk-Version ab.
- Aufgeräumt: Module, die in jedem Start Fehlermeldungen im Protokoll erzeugt haben, werden nicht mehr geladen.

## 0.13.0
- Behoben: Sind an einer Nebenstelle mehrere Geräte angemeldet, klingeln jetzt alle (bisher nur eines). Gilt für Anrufe von außen und von Nebenstelle zu Nebenstelle.
- Behoben: 115, 116117 (ärztlicher Bereitschaftsdienst) und andere 116er-Nummern sowie Ortsnummern ohne Vorwahl ab 4 Stellen gehen jetzt über den Anschluss raus. Eigene Nebenstellen haben Vorrang. Ob Ortsnummern ohne Vorwahl funktionieren, hängt vom Anbieter ab.
- Neu: Auskunftsnummern (118...) zählen zu den teuren Nummern und sind ohne Freigabe gesperrt.
- Behoben: Sonderzeichen wie ; oder " in der Bezeichnung einer Nebenstelle zerstören den Anrufernamen nicht mehr.
- Behoben: Bei "Anrufen" aus Home Assistant sieht die angerufene Nebenstelle die Nummer des Anrufers, nicht mehr ihre eigene.
- Sicherheit: Mit eingeschaltetem SIP-Protokoll steht die PIN der Fernwahl nicht mehr als Klartext in den Wählplan-Zeilen des Logs.

## 0.12.0
- Nicht stören je Nebenstelle: Bei eingehenden Anrufen klingeln Nebenstellen aus der Liste `HOMEPBX_DND` nicht. Sind alle gesperrt, geht der Anruf an den Anrufbeantworter, die Rufumleitung oder bleibt unbeantwortet. Interne Anrufe sind nicht betroffen.
- Sperrliste: Anrufer aus der Liste `HOMEPBX_BLOCK` werden abgewiesen (die Schreibweise der Nummer ist egal).
- Ansage aus Home Assistant: neuer Wählplan `homepbx-announce` spielt eine erzeugte Sprachdatei auf einer Nebenstelle ab.
- Anrufen und Auflegen aus Home Assistant laufen über die vorhandene Schnittstelle (keine Änderung nötig).

## 0.11.0
- Anrufbeantworter: Wird ein Anruf nicht angenommen, spielt die Anlage nach der eingestellten Wartezeit eine Ansage ab und nimmt die Nachricht auf (bis zu 2 Minuten, Datei in `/share/sip_homepbx/messages`). Ein- und Ausschalten, Wartezeit und Ansage steuert die Integration (Variable `HOMEPBX_AB`).
- Eigene Ansage: Mit `*99` vom Handy aus aufnehmen, mit `*98` anhören.
- Die App erhält Zugriff auf den Ordner `share`.

## 0.10.9
- Fehlerbehebung: Die Umleitung per SIP-302 aus 0.10.8 funktioniert in dieser Asterisk-Version nicht (Anwendung "Redirect" fehlt). Anrufer hörten dadurch "Rufnummer nicht bekannt". Der Versuch ist wieder entfernt, die Rufumleitung läuft wie in 0.10.7.

## 0.10.8
- Rufumleitung (Versuch): Der Anruf wird jetzt zuerst per SIP-Weiterleitung (302) an den Anbieter zurückgegeben, damit dieser die Umleitung selbst ausführt. Klappt das nicht, läuft wie bisher die Umleitung über die Telefonanlage.

## 0.10.7
- Rufumleitung (Versuch): Der umgeleitete Anruf geht jetzt immer mit eindeutiger Absenderangabe (Festnetznummer sichtbar) hinaus. Bisher übernahm er die Angaben des anonymen Anrufers, und die Absenderdaten passten nicht zusammen. Der Anbieter meldete danach "Besetzt".

## 0.10.6
- Rufumleitung (Versuch): Der umgeleitete Anruf trägt jetzt eine Umleitungs-Kennung (SIP-Kopfzeile "Diversion" mit der angerufenen Festnetznummer). Manche Anbieter weisen umgeleitete Anrufe sonst als "Besetzt" ab.

## 0.10.5
- Rufumleitung: Die Zielnummer wird vor dem Wählen in die Schreibweise mit 0 umgerechnet (aus +49151… wird 0151…), so wie bei normalen Anrufen. Der Anbieter hatte die Schreibweise mit + abgewiesen („Besetzt").
- Rufumleitung: Der Anrufer hört jetzt den Rufton, solange die Zielnummer klingelt.

## 0.10.4
- Behoben: Nach einem Neustart der App blieben Telefone wie das DECT-Telefon an der FRITZ!Box lange abgemeldet, und Anrufe klingelten dort nicht. Die Nebenstellen melden sich jetzt spätestens alle 5 Minuten neu an und sind nach einem Neustart schnell wieder erreichbar.

## 0.10.3
- Fernwahl: Die Aufforderungstöne für PIN und Zielnummer waren zu kurz und gingen am Handy unter. Jetzt piept es wiederholt, bis du die Eingabe beginnst (PIN: hoher Piepton, Zielnummer: tieferer, längerer Ton). Die Anlage wartet nach dem Abnehmen zwei Sekunden, bevor die Töne starten.

## 0.10.2
- Behoben: Bei der Fernwahl brach die PIN-Abfrage sofort ab, sodass jede PIN als falsch galt. Der Aufforderungston war falsch angegeben. Die Anlage spielt jetzt einen kurzen Ton und wartet dann auf die Eingabe von PIN und Zielnummer.

## 0.10.1
- Behoben: Bei ausgehenden Anrufen war am Telefon (zum Beispiel DECT an der FRITZ!Box) kein Freizeichen zu hören, obwohl der Anruf durchging. Die Anlage erzeugt jetzt selbst ein Freizeichen, bis der Angerufene abnimmt.

## 0.10.0
- Neu: Rufnummer unterdrücken. Schaltet die Integration SIP HomePBX (ab 0.14.0) das ein, gehen alle ausgehenden Anrufe ohne Absendernummer raus (Anrufer-ID „unterdrückt"). Das gilt für alle Nebenstellen, auch für DECT-Telefone an einer FRITZ!Box.
- Die Anschlüsse senden dazu die Kennung im Kopf des Anrufs (P-Asserted-Identity) mit, wie es Anbieter für die Unterdrückung erwarten.
- Ohne Meldung der Integration bleibt die Nummer sichtbar wie bisher.

## Hinweis (ohne neue App-Version)
- Anschlüsse, Nebenstellen und das SIP-Protokoll lassen sich jetzt in der Integration SIP HomePBX (ab 0.12.0) einstellen: Einstellungen → Geräte & Dienste → SIP HomePBX → Konfigurieren. Die Integration schreibt die Werte in diese App und startet sie neu. Die App muss nur noch geöffnet werden, um das Protokoll zu lesen. Die Einstellungen hier in der App funktionieren weiter wie bisher.

## 0.9.0
- Neu: Anbieter-Vorlagen. Bei einem Anschluss die Art wählen (deutsche_glasfaser, telekom, vodafone, 1und1, o2, sipgate, fritzbox), dann sind Server und Hinweise vorbelegt. Der Server muss nicht mehr eingetragen werden. generic bleibt für alle anderen Anbieter. Ein eingetragener Server hat immer Vorrang.
- Im Protokoll steht beim Start je Anschluss ein Hinweis, welche Zugangsdaten der Anbieter erwartet (zum Beispiel Rufnummer im Format +49 bei der Telekom).
- Neu: Die App meldet den echten Anmeldestatus jedes Anschlusses (angemeldet, abgelehnt, nicht angemeldet) alle 15 Sekunden an die Integration SIP HomePBX (ab 0.9.0), die ihn in Klartext erklärt.
- Vodafone hat keinen festen Server vorbelegt, weil er je Anschluss verschieden ist. Er steht in den Zugangsdaten von Vodafone.

## 0.8.0
- Die Sperren (Ausland, teure Nummern, Notruf 110/112) werden jetzt in Home Assistant bei der Integration SIP HomePBX (ab 0.8.0) geschaltet, nicht mehr in der App. Die Optionen `allow_international`, `block_premium` und `allow_emergency` sind entfallen.
- Solange die Integration nichts gemeldet hat (z. B. kurz nach dem Start der App), ist alles gesperrt.
- Wichtig: Nach dem Update sind Ausland, teure Nummern und Notruf zunächst gesperrt. Bei Bedarf in der Integration einschalten.

## 0.7.0
- Neu: Fernwahl. Eine freigegebene Handynummer ruft die Festnetznummer an, die Anlage nimmt ab und fragt nach der PIN. Danach kommt ein Freiton und man wählt die Zielnummer (mit # abschließen). Mit 0 klingeln die Telefone im Haus.
- Es gelten dieselben Sperren wie sonst (Ausland, teure Nummern, Notruf). Als Absender erscheint die Festnetznummer.
- Nach 6 falschen PINs ist die Fernwahl gesperrt, ein Gespräch dauert höchstens eine Stunde.
- Die Einstellungen (Schalter, PIN, erlaubte Nummern) liegen in der Integration SIP HomePBX ab Version 0.7.0, nicht in der App.
- Behoben: Nach dem Auflegen lief der Dialplan teilweise noch einmal weiter (Anweisung h unvollständig).
- Anschlüsse erkennen Wähltöne (DTMF) jetzt automatisch (dtmf_mode=auto).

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
