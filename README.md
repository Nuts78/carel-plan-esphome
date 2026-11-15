# Carel-Wärmepumpe über pLAN mit ESP32/ESPHome in Home Assistant

Alle wichtigen Werte einer Wärmepumpe mit **Carel c.pCO mini** lassen sich passiv auslesen: Ein ESP32 mit RS485-Modul hört parallel auf der Leitung zwischen Regler und Touch-Display (pLAN) mit. Am Regler ändert sich nichts, das Display arbeitet normal weiter.

- **Getestet an:** Firevision Austria MONOBLOK FV10EVI R32 (Hersteller existiert nicht mehr), Carel c.pCO mini, Display pGDx 7" Touch. Baugleiche China-Monoblocks mit diesem Regler/Display sollten gleich funktionieren; Registernummern können je nach Software abweichen.
- **Funktioniert:** Vorlauf, Rücklauf, Außen, Warmwasser, Heißgas, Sauggas, Verdampfer, Hoch-/Niederdruck, Kompressor-Drehzahl und -Anforderung, Pumpenleistung, Überhitzung, Betriebsart, Status, alle drei Sollwerte.
- **Noch offen:** Schreiben (Sollwerte ändern) – Protokoll ist mitgeschnitten, Senden scheiterte bisher an der Hardware (siehe unten).

## Dateien

| Datei | Zweck |
| --- | --- |
| [`esphome/carel-plan-mithoeren.yaml`](esphome/carel-plan-mithoeren.yaml) | **Erprobt.** Nur mithören, alle Werte nach Home Assistant |
| [`esphome/experimentell/carel-plan-aktiv-xy485.yaml`](esphome/experimentell/carel-plan-aktiv-xy485.yaml) | Experimentell: ESP meldet sich als Teilnehmer 16 an (mit XY-485 **nicht** funktionsfähig, Display meldet kurz „Controller Offline“) |
| [`esphome/experimentell/carel-plan-aktiv-tcan485.yaml`](esphome/experimentell/carel-plan-aktiv-tcan485.yaml) | Experimentell: gleiche Funktion für LILYGO T-CAN485 (ungetestet, Pins prüfen) |
| [`secrets.example.yaml`](secrets.example.yaml) | Vorlage für `secrets.yaml` |

## Was nicht funktioniert hat: Klemme 13 (BMS/Fieldbus)

Klemme 13 ist bei diesem Gerät ein Kaskaden-Bus: Die WP ist dort selbst Master und schreibt an eine „Slave 2“-Einheit, antwortet aber auf keine Modbus-Anfrage.

| Versuch | Ergebnis |
| --- | --- |
| Modbus RTU 4800–57600 Baud, 8N1/8E1/8N2 | keine Antwort |
| Adressen 1, 2, 3, 10, 16, 17, 247 | keine Antwort |
| Carel-Supervisor-Protokoll (ENQ + Adresse) | keine Antwort |
| Jumper oben/unten, Netzwerk EIN/AUS, Master/Slave | keine Antwort; „Slave + Modbus“ legte das Display lahm |
| Mithören als „Slave 2“ | nur wenige Werte, nur im Kaskadenbetrieb |

Klemme 14 (Fieldbus 1) geht zum Inverter – nicht anfassen.

## Hardware und Verdrahtung

Der ESP hängt parallel an der grünen 3-poligen Klemme auf der Rückseite des Displays. Die orange Klemme G/G0 ist die Versorgung und bleibt unberührt.

| Display-Klemme | RS485-Modul (XY-485) |
| --- | --- |
| „+“ (gelbe Ader) | B− (Modul vertauscht beschriftet – kommen keine Daten: A/B tauschen) |
| „−“ (weiße Ader) | A+ |
| „○“ | GND |

ESP → Modul: 3V3 → VCC, GND → GND, GPIO17 → TXD, GPIO16 → RXD. 120-Ω-Abschluss am Modul nicht aktivieren. ESP über eigenes USB-Netzteil versorgen.

**Wichtig:** Die Leitung läuft mit **62 500 Baud** und einem 9. Bit, das der Parität EVEN entspricht (also `8E1`). Mit 8N1 kommen nur einzelne Adressbytes durch.

## pLAN-Protokoll

Token-Ring mit drei Rahmentypen. Regler = **0x01**, Display = **0x20** (32). Die Datenrahmen enthalten normale Modbus-PDUs; die Registernummern entsprechen der Variablenliste des Carel-Programms.

| Rahmen | Aufbau | Prüfung | Beispiel |
| --- | --- | --- | --- |
| Token / ACK (4 Byte) | `[dst] [typ] [src] [chk]`; typ 01 = Token, 03 = ACK | Summe aller Bytes = 0xFF | `20 01 01 DD`, `01 03 20 DB` |
| Knotentabelle (12 Byte) | `[dst] 02 [src] [b3 b2 b1 b0] 00 00 00 00 [chk]`; Bitmaske der Teilnehmer, Bit n = Adresse n+1 | Summe = 0xFF | `10 02 01 80 00 00 01 00 00 00 00 6B` |
| Daten (variabel) | `[dst] 6E [len_hi] [len_lo] [src] [Modbus-PDU] [seq_hi] [seq_lo] [crc_lo] [crc_hi]`; len = Gesamtlänge | Modbus-CRC16 über alles davor | `01 6E 00 0F 20 01 03 00 BC 00 1E 00 58 03 27` |
| Identifikation (14 Byte) | Typ 0x52, vom Display ca. alle 30 s | – | `01 52 05 20 87 20 53 09 01 04 08 00 03 73` |

- Anfragen des Displays: Unit-ID 01 (`01 03 …`); Antworten des Reglers: Unit-ID 00 (`00 03 …`). Sequenznummer in Anfrage und Antwort gleich.
- **Einladung/Anmeldung:** Der Regler schickt etwa alle 10 s seine Knotentabelle an jede Adresse 0x02–0x1F (Abstand ~25 ms). Fehlt ein Teilnehmer, startet er einen Suchlauf mit Maske `FF FF FF FF` und löscht das Bit jeder Adresse, die nicht antwortet. Das Display meldet sich an, indem es die Tabelle **unverändert** zurückschickt (nach ~3 ms); der Regler wiederholt einmal, dann bekommt das Display den Token.
- **Schreiben durch das Display:** Beim Bestätigen schreibt es alle drei Sollwerte einzeln mit FC06 (Reihenfolge Reg 2, 1, 3, Wert × 10), z. B. WW-Sollwert 11,0 °C: `01 6E 00 0F 20 | 01 06 00 03 00 6E | 00 22 | C3 C4`. Der Regler antwortet mit Echo. Teilweise setzt das Display vorher Reg 486 = 1 (Edit-Flag).

## Register

| Register (FC03) | Inhalt | Umrechnung |
| --- | --- | --- |
| 1 | Heizsollwert | ÷ 10 → °C |
| 2 | Kühlsollwert | ÷ 10 → °C |
| 3 | Warmwasser-Sollwert | ÷ 10 → °C |
| 188 | Rücklauf (B1) | ÷ 10 → °C |
| 189 | Vorlauf (B2) | ÷ 10 → °C |
| 190 | Außentemperatur (B3) | ÷ 10 → °C |
| 191 | Heißgas (B4) | ÷ 10 → °C |
| 192 | Sauggas (B5) | ÷ 10 → °C |
| 193 | Hochdruck (B6) | ÷ 10 → bar |
| 194 | Niederdruck (B7) | ÷ 10 → bar |
| 195 | Warmwasser (B8) | ÷ 10 → °C |
| 196 | Verdampfer (B9) | ÷ 10 → °C |
| 198 | Pumpenleistung | ÷ 10 → % |
| 203 | Kompressor-Anforderung | ÷ 10 → % |
| 205 | Kompressor-Drehzahl | ÷ 10 → rps |
| 211 | Saug-Überhitzung | ÷ 10 → K |
| 212 | Betriebsart | Rohwert |
| 217 | Gerätestatus | Rohwert |
| 486 | Edit-Flag des Displays | Rohwert |

Weitere zyklische Abfragen des Displays (Bedeutung noch offen): FC02 ab 0/8 (240–248 digitale Zustände/Alarme), FC01 ab 32 (96 Coils), FC04 ab 0 (4 Input-Register), FC03 ab 434 (u. a. Jahr).

## Schreiben: Stand

Ziel: ESP meldet sich als dritter Teilnehmer (Adresse 0x10) an und sendet dieselben FC06-Rahmen wie das Display.

- **Mit XY-485 (automatische Richtungsumschaltung):** Der Regler bemerkt die Antwort auf seine Einladung, kann sie aber nicht lesen. Er schweigt ~200 ms, startet einen kompletten Suchlauf, das Display zeigt ~3 s „Controller Offline“ – auch bei Byte für Byte korrektem Rahmen und 3 ms Pause.
- **Vermutete Ursache:** Solche Module treiben nur die „0“-Bits aktiv, „1“-Bits über Bias-Widerstände – bei 62,5 kBaud offenbar zu schwach.
- **Nächster Versuch:** LILYGO T-CAN485 (MAX13487, treibt beide Pegel) oder MAX485-Modul mit DE/RE am GPIO. Ergebnisse folgen.
- Die experimentellen YAMLs haben eine **Notbremse**: Senden höchstens 30 s, Abbruch, wenn das Display 3 s stumm ist. Die Wärmepumpe lief bei allen Fehlversuchen normal weiter.

## Haftung

Alles auf eigene Gefahr. Mithören ist rückwirkungsfrei, Senden greift in die Kommunikation des Reglers ein. Registernummern gelten für dieses Gerät und können bei anderer Software abweichen. Ergänzungen für andere Geräte gerne als Issue oder Pull Request.
