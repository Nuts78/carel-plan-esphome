# Carel-Wärmepumpe über pLAN mit ESP32/ESPHome in Home Assistant

> **English summary:** Integrate a heat pump with a **Carel c.pCO mini** controller and pGDx touch display into **Home Assistant** via the **pLAN** display bus using an ESP32 and **ESPHome** – no Modbus/BMS port or vendor gateway needed.
>
> - **Listen-only** (any ESP32 + RS485 module): all values the display shows – temperatures B1–B9, pressures, compressor speed and demand, setpoints, states, alarms.
> - **Read and write** (LILYGO T-CAN485): the ESP joins the bus as node 0x10 and sends its own Modbus requests (FC03/FC02 reads, FC06 writes with read-back).
> - Key facts: 62 500 baud, 8 data bits + 9th bit + 1 stop. **The 9th bit is an address mark** (1 only on the first byte of a frame), not parity – sending with 8E1 fails. Frames: token/ACK `[dst][01|03][src][chk]`, node table `[dst] 02 [src] [mask×4] 00×4 [chk]`, data = Modbus PDU wrapped as `[dst] 6E [len] [src] [PDU] [seq] [CRC16]`. Controller 0x01, display 0x20. Register = Carel variable tag − 400000.
> - To join: reply to the controller's node-table invitation with **your own bit set**, then return the token after each request.
> - Use a **single ground star point** at the display terminal, otherwise inverter noise corrupts the bus at high compressor speeds.
>
> Tested on a Firevision FV10EVI R32 monoblock (Chinese OEM, similar to SPRSUN/ThermoFLUX units with Carel controllers). Full documentation below is in German – questions and reports for other units are welcome as issues.

Wärmepumpen mit **Carel c.pCO mini** und Touch-Display lassen sich über die Display-Leitung (pLAN) in Home Assistant einbinden. Ein ESP32 mit RS485-Modul hängt parallel an der Leitung zwischen Regler und Display:

- **Mithören** ist rückwirkungsfrei und liefert alle Werte, die das Display abfragt.
- **Selbst lesen** geht ebenfalls: Der ESP meldet sich als dritter Teilnehmer (Adresse 0x10) am Bus an und fragt beliebige Register ab.
- **Schreiben** (Sollwerte, Heizkurve, Differenzen) funktioniert seit 28.11.2026 per FC06 mit Rücklesen.

**Getestet an:** Firevision Austria MONOBLOK FV10EVI R32 (Hersteller existiert nicht mehr, vermutlich umgelabeltes China-OEM, baugleich mit ThermoFLUX/TF10DC; Registerbelegung ähnlich SPRSUN mit Carel-Regler), Carel c.pCO mini, Inverter Carel Power+, Display pGDx 7" Touch. Registernummern können bei anderer Software abweichen.

## Stand (Dezember 2026)

| Funktion | Stand |
| --- | --- |
| Mithören (Temperaturen, Drücke, Kompressor, Sollwerte, Zustände, Alarme) | läuft seit Mitte November stabil |
| Als Teilnehmer 0x10 anmelden und selbst lesen | erprobt (LILYGO T-CAN485) |
| Schreiben per FC06 mit Echo und Rücklesen | erprobt, u. a. Kühlsollwert, ECO-Heizkurve, Einschalt-Differenz, Pumpen-ΔT |
| Dauerhaft angemeldet bleiben | **noch nicht zuverlässig**, siehe „Bekannte Probleme“ |
| Klemme 13 (BMS/Fieldbus2) als Modbus-Slave | funktioniert nicht, nur Mitlesen im Kaskadenbetrieb |

## Dateien

| Datei | Zweck |
| --- | --- |
| [`esphome/carel-plan-mithoeren.yaml`](esphome/carel-plan-mithoeren.yaml) | **Einstieg.** ESP32 + XY-485, nur mithören, alle Werte nach Home Assistant |
| [`esphome/carel-plan-lilygo-tcan485.yaml`](esphome/carel-plan-lilygo-tcan485.yaml) | LILYGO T-CAN485: mithören, als 0x10 anmelden, selbst lesen (Senden per RMT mit korrektem 9. Bit). Noch ohne Schreibfunktion |
| [`esphome/carel-plan-bus-monitor.yaml`](esphome/carel-plan-bus-monitor.yaml) | Diagnose: zählt gültige/fehlerhafte Rahmen, Störbytes, Regler-Suchläufe, Bus-Pausen. Ideal als zweites Board, um ein sendendes Board zu kontrollieren |
| [`secrets.example.yaml`](secrets.example.yaml) | Vorlage für `secrets.yaml` |

Die früheren Dateien `esphome/experimentell/*` sind entfernt: Sie sendeten das 9. Bit als Parität (falsch, siehe unten) und funktionierten deshalb nicht.

## Hardware und Verdrahtung

Der ESP hängt parallel an der grünen 3-poligen Klemme auf der Rückseite des Displays. Die orange Klemme G/G0 ist die Versorgung und bleibt unberührt.

| Display-Klemme | XY-485 | LILYGO T-CAN485 |
| --- | --- | --- |
| „+“ (gelbe Ader) | B− | B |
| „−“ (weiße Ader) | A+ | A |
| „○“ | GND | GND |

- Kommen keine Daten: A/B tauschen (die XY-485-Module sind teils vertauscht beschriftet).
- 120-Ω-Abschluss am Modul **nicht** aktivieren.
- XY-485: ESP 3V3 → VCC, GND → GND, GPIO16 → RXD. Zum reinen Mithören **keinen** `tx_pin` konfigurieren, damit das Board beim Booten nichts auf den Bus gibt.
- LILYGO T-CAN485 (Revision „XY_32_CAN+RS485 V1.2“, ESPHome-Board `esp32dev`): RS485 RX GPIO21, TX GPIO22, EN GPIO17 = HIGH, SE GPIO19 = HIGH, 5-V-Boost GPIO16 = HIGH, WS2812-LED an GPIO4. Der MAX13487E schaltet die Richtung selbst um und treibt beide Pegel aktiv.

### Erdung: ein GND-Sternpunkt (wichtig!)

Mit getrennten Massebezügen kamen beim LILYGO ab ca. 60 rps Kompressordrehzahl bis zu 1 300 Störbytes/s und kaum noch gültige Rahmen (Inverter-Störungen als Gleichtakt auf dem Bus). Lösung: **ein einziger GND-Sternpunkt am Display-„○“**, an den alle Boards ihr RS485-GND legen. Keine zweite Masseverbindung über Netzteil oder Gehäuse. Danach liefen beide Boards bis 75 rps mit ~200 gültigen Rahmen/s und 0 Störbytes.

## pLAN-Protokoll

- **62 500 Baud, 8 Datenbits + 9. Bit + 1 Stoppbit.**
- **Das 9. Bit ist eine Adressmarke, keine Parität:** 1 nur im ersten Byte eines Rahmens, 0 in allen weiteren. Zum Lesen reicht ein UART mit `8E1` (Paritätsfehler werden durchgelassen). Zum **Senden** muss das 9. Bit exakt stimmen. Mit 8E1 verwirft der Regler die Rahmen, startet einen Suchlauf, und das Display zeigt „Controller Offline“. Die LILYGO-Firmware sendet deshalb bitgenau per RMT (`remote_transmitter`, GPIO22 invertiert).
- Adressen: Regler **0x01**, Display **0x20**, ESP **0x10**.

| Rahmen | Aufbau | Prüfung | Beispiel |
| --- | --- | --- | --- |
| Token / ACK (4 Byte) | `[dst] [typ] [src] [chk]`; typ 01 = Token, 03 = ACK | Summe aller Bytes = 0xFF | `20 01 01 DD`, `01 03 20 DB` |
| Knotentabelle (12 Byte) | `[dst] 02 [src] [b3 b2 b1 b0] 00 00 00 00 [chk]`; Bitmaske der Teilnehmer, Bit n = Adresse n+1 | Summe = 0xFF | `10 02 01 80 00 00 01 00 00 00 00 6B` |
| Daten (variabel) | `[dst] 6E [len_hi] [len_lo] [src] [Modbus-PDU] [seq_hi] [seq_lo] [crc_lo] [crc_hi]`; len = Gesamtlänge | Modbus-CRC16 über alles davor | `01 6E 00 0F 20 01 03 00 BC 00 1E 00 58 03 27` |
| Identifikation (14 Byte) | Typ 0x52, vom Display ca. alle 30 s | – | `01 52 05 20 87 20 53 09 01 04 08 00 03 73` |

- Anfragen: Unit-ID 01 (`01 03 …`); Antworten des Reglers: Unit-ID 00 (`00 03 …`). Sequenznummer in Anfrage und Antwort gleich.
- Der Regler gibt den Token nach ~1–2 ms weiter, das Display nach ~7–9 ms.

### Anmelden als dritter Teilnehmer

1. Der Regler schickt etwa alle 10 s seine Knotentabelle an jede Adresse 0x02–0x1F (Abstand ~25 ms) – das ist die Einladung.
2. Der neue Teilnehmer schickt die Tabelle **mit seinem eigenen Bit** zurück (für 0x10: `00 00 80 00`), z. B. `01 02 10 80 00 80 01 00 00 00 00 EB`. Unverändert spiegeln reicht nicht, dann wiederholt der Regler die Einladung endlos.
3. Der Regler übernimmt die Tabelle, wiederholt sie, der ESP spiegelt erneut, danach kommt der Token `10 01 01 ED`.
4. Ab da kreist der Token zwischen Regler, Display und ESP. Wer nichts zu senden hat, gibt ihn sofort zurück (`01 01 10 ED`).
5. Fehlt ein Teilnehmer bzw. geht der Token verloren, startet der Regler einen Suchlauf mit Maske `FF FF FF FF` und streicht jede Adresse, die nicht antwortet.

Vom Einschalten bis zum ersten Token dauert es bis zu ~10 s (nächste Einladung).

### Lesen und Schreiben (pro Token genau eine Anfrage)

```
Regler → ESP   10 01 01 ED                         Token
ESP → Regler   01 6E 00 0F 10 | 01 03 00 01 00 03 | 10 00 | A7 01   Anfrage FC03 Reg 1..3
Regler → ESP   10 03 01 EB                         ACK
ESP → Regler   01 01 10 ED                         Token ZURÜCK (sonst ~200 ms später Suchlauf)
Regler → ESP   10 6E 00 12 01 | 00 03 06 01 4A 00 C8 00 64 | 10 00 | …   Antwort
ESP → Regler   01 03 10 EB                         ACK
```

Schreiben läuft genauso mit FC06; der Regler antwortet mit einem Echo (Unit 0x00), Beispiel Kühlsollwert 20,0 → 20,5 °C:

```
01 6E 00 0F 10 | 01 06 00 02 00 CD | 10 00 | D7 FE     Anfrage
10 6E 00 0F 01 | 00 06 00 02 00 CD | 10 00 | EA 73     Echo
```

- Das Edit-Flag des Displays (Reg 486) ist dafür **nicht** nötig.
- Bewährte Regeln: nur Register aus einer Freigabeliste mit festen Grenzen schreiben, jeden Auftrag genau einmal senden, Erfolg erst nach Echo **und** Rücklesen melden, gleiche Werte nicht erneut senden, nie zyklisch schreiben (Speicher-Schreibzyklen, Reg 62 `1_MemWritingsNo`).
- **Nicht freigeben:** EVD-/EEV-Parameter (99–181), Fühler-Offsets (300–308), Drehzahlgrenzen (18–20), Passwörter.

Das Display selbst schreibt beim Bestätigen alle drei Sollwerte einzeln (Reihenfolge Reg 2, 1, 3, Wert × 10) und setzt teilweise vorher Reg 486 = 1.

## Register

Registernummer = Carel-Variablen-Tag minus 400000 (z. B. `1_CW_InTemp` 400188 → 188). Temperaturen, Drücke, Prozent und rps sind mit 10 skaliert.

| Register | Inhalt | Umrechnung |
| --- | --- | --- |
| 1 / 2 / 3 | Heiz- / Kühl- / Warmwasser-Sollwert | ÷ 10 → °C |
| 4 / 5 | WW-Differenz ein / aus | ÷ 10 → K |
| 6 / 7 | Einschalt- / Abschalt-Differenz Heizen | ÷ 10 → K |
| 8 / 9 / 10 | Regler Kp / Ti / Td | Rohwert (Skalierung offen) |
| 11 / 12 | Pumpenmodus / Lüftermodus (2 = Energiesparmodus) | Rohwert |
| 13 / 14 | Zusatzheizung Verzögerung (s) / ab Außentemperatur | roh / ÷ 10 → °C |
| 15 | Pumpe ΔT-Sollwert | ÷ 10 → K |
| 18 / 19 / 20 | Kompressor Start- / Max- / Min-Drehzahl | ÷ 10 → rps |
| 188 … 196 | B1 Rücklauf, B2 Vorlauf, B3 Außen, B4 Heißgas, B5 Sauggas, B6 Hochdruck (bar), B7 Niederdruck (bar), B8 Warmwasser, B9 Verdampfer | ÷ 10 |
| 197 / 198 | Lüfter Y1 / Pumpe Y3 | ÷ 10 → % |
| 203 / 204 / 205 | Kompressor-Anforderung % / Soll-Drehzahl / Ist-Drehzahl rps | ÷ 10 |
| 206 / 207 / 208 | Verdampfungstemperatur / EEV1-Schritte (roh) / Heißgas-Überhitzung | ÷ 10 |
| 210 / 211 | EVD-Schutzstatus (roh) / Saug-Überhitzung (K) | – / ÷ 10 |
| 212 / 216 / 217 | Betriebsart / Regel-Isttemperatur (= B1) / Gerätestatus | roh / ÷ 10 / roh |
| 280–283, 291–293, 337 | ECO-Heizkurve X1–X4 / Y1–Y3 / Y4 | ÷ 10 → °C |
| 333–335 | Inverter Leistung / Spannung / Strom | Rohwert |
| 434–438 | Datum / Uhrzeit | Rohwert |
| **439** | **wirksamer Heizsollwert** (aus der ECO-Kurve) | ÷ 10 → °C |
| 486 | Edit-Flag des Displays | Rohwert |

Discrete Inputs (FC02): 0 Einheit EIN, 1 Durchflussschalter, 2 Fern-EIN/AUS, 7 4-Wege-Ventil (Abtauen), 10 Kurbelwannenheizung, 11 3-Wege-Ventil WW, 12 E-Heizung, 127 Alarm niedrige Überhitzung, 128 Alarm LOP, 178 Pumpe, 179 Kompressor, 183 Endpumpe, 238/239 Modus Heizen/WW.

Das Display fragt im Ruhezustand nur FC03 1–27, 187–217, 434–438, FC02 0–247 und einige Coils ab. ECO-Kurve, Reg 439 und Inverter-Werte kommen nur, wenn die passende Display-Seite offen ist oder der ESP selbst abfragt.

## Erkenntnisse zur Regelung

- **Geregelt wird auf B1 (Rücklauf)**, nicht auf den Vorlauf. Reg 216 ist identisch mit B1.
- Im **ECO-Modus** (Lüftermodus/„Einheitenmodus“ = Energiesparmodus) ist Reg 1 wirkungslos. Der tatsächliche Sollwert kommt aus der ECO-Heizkurve und steht in **Reg 439**. Außerdem begrenzt ECO die Drehzahl je nach Außentemperatur.
- Der Verdichter wird über einen PI-Regler angefordert (Start ab ~30 % Anforderung, Stopp bei 0 %), nicht über eine reine Hysterese. Unterhalb der Mindestleistung (30 rps) taktet er trotzdem.
- Die **Einschalt-Differenz (Reg 6)** bestimmt, wie weit B1 unter den Sollwert fallen muss, bevor er nach einem „fertig“ wieder anläuft. Mit 8 K und abgesenkter Heizkurve standen wir nach Abtauungen bis zu 2 h; mit 5 K läuft er nach wenigen Minuten wieder an.
- **Abtauung:** Der Regler startet sie selbst, wenn B3 (außen) − B9 (Verdampfer) eine Schwelle überschreitet (bei unserem Gerät 7 K über −2 °C, 6 K bis −10 °C, 5 K darunter; Mindestabstand 50–75 min; Dauer 1–8 min).
- **Sitz des Außenfühlers B3:** Saß bei unserem Gerät direkt am Lamellenblock. Bei jeder Abtauung sprang er auf 23–33 °C, die Heizkurve rechnete danach mit „warm draußen“, und im Betrieb maß er die schon abgekühlte Luft. B3 deshalb mit Abstand zum Wärmetauscher montieren. Er geht auch in die Abtau-Entscheidung ein.
- Saug-Überhitzung (Reg 211) zeigte oft ~0 K, das EEV stand am unteren Anschlag und der EVD-Schutzstatus (Reg 210) war 2 (vermutlich LowSH-Schutz). Widersprüchliche Messwerte deuten eher auf einen schlecht sitzenden Sauggasfühler B5 als auf Überfüllung – vor dem Kältetechniker Fühlersitz prüfen.

## Bekannte Probleme

- **Display hängt nach Neustart („Controller Offline“, Display-Log `Err:99 Node:1`):** Startet das Display neu, während ein ESP dauerhaft als Teilnehmer angemeldet ist und selbst abfragt, kommt das Display nicht mehr zum Zug bzw. kann sich nicht anmelden; der Regler reagiert mit Suchläufen. Früher half nur, die WP ~10 min stromlos zu machen. Es reicht aber, den ESP verstummen zu lassen (Senden aus) – dann meldet sich das Display sofort wieder an. Bis das sauber gelöst ist: **Senden nur kurzzeitig** (30-s-Modus) für Lese- und Schreibaufträge, nicht im Dauerbetrieb. Ein „Display-Wächter“ (Senden pausieren, wenn das Display fehlt) ist in Arbeit.
- **Neustart/OTA eines sendenden Boards** kann den Bus kurz auf „0“ ziehen → „Controller Offline“. Abhilfe in der LILYGO-Firmware: RS485-Baustein erst 500 ms nach dem Boot einschalten und vor jedem Neustart (`on_shutdown`) zuerst Senden und dann den Baustein abschalten.
- **XY-485 als Sender ungeeignet:** Solche Module treiben nur die „0“-Bits aktiv, „1“-Bits über Bias-Widerstände – bei 62,5 kBaud zu schwach. Zum Senden ein Board mit echtem Treiber (MAX13487E, MAX485 mit DE/RE am GPIO) verwenden.

## Was nicht funktioniert hat: Klemme 13 (BMS/Fieldbus2)

Klemme 13 ist bei diesem Gerät ein Kaskaden-Bus: Die WP ist dort selbst Master (Modbus RTU 19200 8N2) und schreibt an eine „Slave 2“-Einheit, antwortet aber auf keine Modbus-Anfrage.

| Versuch | Ergebnis |
| --- | --- |
| Modbus RTU 4800–57600 Baud, 8N1/8E1/8N2 | keine Antwort |
| Adressen 1, 2, 3, 10, 16, 17, 247 | keine Antwort |
| Carel-Supervisor-Protokoll (ENQ + Adresse) | keine Antwort |
| Jumper oben/unten, Netzwerk EIN/AUS, Master/Slave | keine Antwort; „Slave + Modbus“ legte das Display lahm |
| Mithören als „Slave 2“ | nur wenige Werte, nur im Kaskadenbetrieb |

Klemme 14 (Fieldbus1) geht zum Inverter und Lüfter – nicht anfassen.

## Nützliches

- Service-Passwort am Display bei unserem Gerät: Benutzer 0000, Service 1234, Hersteller 0815 (Werkseinstellungen, können abweichen).
- Eine echte Lüfterdrehzahl gibt es am pLAN nicht, nur die Ansteuerung Y1 in % (der Lüfter hängt am Fieldbus1).
- ESPHome bildet die `unique_id` aus dem Entitätsnamen: Namen in einer laufenden Installation nicht umbenennen, sonst entstehen neue Entitäten und Verläufe/Helfer brechen.

## Haftung

Alles auf eigene Gefahr. Mithören ist rückwirkungsfrei, Senden und Schreiben greifen in die Kommunikation und die Parameter des Reglers ein. Registernummern gelten für dieses Gerät und können bei anderer Software abweichen. Ergänzungen für andere Geräte gerne als Issue oder Pull Request.
