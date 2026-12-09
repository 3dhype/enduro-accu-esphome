# Enduro-accu uitlezen met ESPHome

Een ESP32 leest via Bluetooth een Enduro lithium-accu (LiFePO4) uit, zonder de Enduro-app. Je ziet
de waarden op een eigen webpagina, en als je wilt ook in Home Assistant.

**Alleen lezen.** De ESP32 verandert niets aan de accu. Hij verbindt een paar seconden en
verbreekt de verbinding dan weer.

In deze map:

- `enduro-accu.yaml`: de ESPHome-configuratie voor de ESP32.
- `blueprints/accu_bijladen_goedkoop_uur.yaml`: een optionele Home Assistant-blueprint die de
  accu via een slimme stekker bijlaadt op een goedkoop uur (zie onderaan).

## Welke accu's

Getest met een Enduro 12 V 30 Ah LiFePO4. Waarschijnlijk werkt het ook met andere Enduro-accu's die:

- in de app **ENDURO PRO** verschijnen (van Haidi Energy), en
- in een Bluetooth-scanner een naam hebben die begint met **`HD`**.

## Wat je ziet

Laadniveau, spanning, stroom, resterende en volle capaciteit, laadcycli, twee temperaturen, de
vier celspanningen en het tijdstip van de laatste meting.

Twee dingen zijn nog niet bevestigd:

- **Stroom:** het teken (laden of ontladen) en de schaal zijn nog niet nagemeten tijdens laden en
  ontladen.
- **Laadcycli en temperaturen:** de betekenis is afgeleid, niet officieel.

## Installeren

1. Kopieer `secrets.yaml.example` naar `secrets.yaml` en vul je wifi en wachtwoorden in.
2. Flash `enduro-accu.yaml` op een ESP32 (bijvoorbeeld een ESP32 DevKit) met
   [ESPHome](https://esphome.io). Getest met ESPHome 2026.11.2.
3. Zet de ESP32 binnen zo'n 10 meter van de accu.
4. **Sluit de Enduro-app op je telefoon helemaal af.** De accu accepteert maar één verbinding
   tegelijk.
5. Open `http://enduro-accu.local`. Onder **Gevonden accu** staat na een halve minuut het
   Bluetooth-adres. Niets gevonden? Druk op **Zoek accu**.
6. Vul dat adres in bij `accu_mac` bovenin `enduro-accu.yaml` en flash opnieuw.

Na een minuut verschijnen de eerste waarden. Met **Nu uitlezen** lees je de accu direct uit.

Gebruik je geen Home Assistant? Haal dan het blok `api:` weg.

## Instellen

Bovenin `enduro-accu.yaml`, onder `substitutions`:

| Instelling | Standaard | Betekenis |
|---|---|---|
| `accu_mac` | `00:00:00:00:00:00` | Bluetooth-adres van de accu |
| `uitlees_interval` | `5min` | Hoe vaak de ESP32 zelf uitleest, zolang **Automatisch uitlezen** aanstaat |
| `name` / `friendly_name` | `enduro-accu` / `Enduro accu` | Naam van de ESP32 |

Komt er 30 uur lang geen meting binnen, dan worden de waarden *onbekend*. Kijk bij
**Laatste meting** hoe oud de waarden zijn.

## Problemen

- **"Connection open error" of geen verbinding:** de Enduro-app is nog verbonden, of de ESP32
  staat te ver weg.
- **"Geen geldig antwoord":** probeer het nog eens. Blijft het zo, dan gebruikt jouw accu
  misschien een ander protocol.

## Het protocol

Ontcijferd uit een opname van het Bluetooth-verkeer van de app. Er is geen versleuteling of
koppeling nodig.

- **Verbinding:** Nordic UART-service `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`.
- **Vraag:** stuur zonder bevestiging (write without response):
  1. `AT+SLEEP=1,1\r\n` naar `6E400004-…`
  2. direct daarna `5A 13 00 5C E3` naar `6E400002-…`
  3. na 250 ms `AT+EXIT\r\n` naar `6E400004-…`

  Herhaal dit elke halve seconde, om en om met de versievraag `AC BD B0 04 00 00`. De eerste
  vraag blijft vaak onbeantwoord.
- **Antwoord:** komt als notificatie op `6E400003-…`. Het is 166 bytes lang, begint met
  `5A 13 A1` en eindigt met een CRC16-Modbus (little-endian). De waarden zijn big-endian, en de
  plaats is geteld vanaf het begin van het antwoord:

| Plaats | Grootte | Waarde |
|---|---|---|
| 3 | int32 | stroom in mA (teken onbevestigd) |
| 7 | uint32 | ontwerpcapaciteit in mAh |
| 11 | uint32 | volle capaciteit in mAh |
| 15 | uint32 | resterende capaciteit in mAh |
| 19 | uint16 | spanning in mV |
| 21 | uint16 | laadniveau in % |
| 23 | uint16 | laadcycli (waarschijnlijk) |
| 33 | uint16 | temperatuur 1 × 0,1 °C (waarschijnlijk) |
| 35 | uint16 | temperatuur 2 × 0,1 °C (waarschijnlijk) |
| 47 | 4 × uint16 | celspanningen in mV |

**Let op:** schrijf nooit naar service `1D14D6EE-FD63-4FA1-BFA4-8F47B42119F0` (kenmerken
`F7BF3564-…` en `984227F3-…`). Dat is de firmware-update van de Bluetooth-module; schrijven zet
de accu in de updatestand.

## Blueprint: bijladen op een goedkoop uur

Hangt de lader aan een slimme stekker, dan laadt deze blueprint de accu automatisch bij.

- Bij 50 % kiest hij het goedkoopste blok van 4 uur binnen 24 uur. Vanaf dan laadt hij tot
  100 % en zet hij de stekker uit.
- Bij 20 % of lager laadt hij meteen.
- Hij stopt ook na 12 uur laden, of als er een halfuur geen meting binnenkomt.
- Alle niveaus en tijden zijn instelbaar.

**Prijzen:** geef een prijssensor met verwachting op. Herkend worden de attributen `forecast`
(bijvoorbeeld Zonneplan), `raw_today` en `raw_tomorrow` (bijvoorbeeld Nord Pool), `prices` en
`data`, met prijzen per uur of per kwartier. Zonder prijssensor begint het laden op een vaste
tijd, standaard 02:00.

**Uitlezen:** geef **Nu uitlezen** op als uitleesknop en **Automatisch uitlezen** als schakelaar.
De blueprint zet die schakelaar dan uit en laat zelf uitlezen: elke dag op een vaste tijd
(standaard 15:00, dan zijn de prijzen van morgen meestal bekend), elke 5 minuten als de lader
aanstaat of het laden moet beginnen, en elk uur opnieuw als de dagelijkse meting mislukt.
Vind je één meting per dag te weinig, laat de schakelaar dan weg: dan leest de ESP32 gewoon
elke 5 minuten.

Na flink gebruik van de accu kun je het beste even op **Nu uitlezen** drukken, zodat het laden
meteen wordt gepland.

**Installeren:**

1. Zet `blueprints/accu_bijladen_goedkoop_uur.yaml` in Home Assistant in
   `config/blueprints/automation/`, en herlaad de automations.
2. Maak twee helpers aan: een **schakelaar** (input_boolean), bijvoorbeeld "Accu bijladen", en
   een **datum en tijd** (input_datetime met datum én tijd), bijvoorbeeld "Accu laden vanaf".
3. Maak een automation van de blueprint en kies de sensoren, de stekker en de helpers.

Zet je de helper "bijladen" zelf aan, dan laadt hij nu tot vol. Zet je hem uit, dan stopt het
laden. Er wordt alleen geschakeld op een meting die minder dan 10 minuten oud is.

Gebruik op eigen risico. Dit project is niet van of goedgekeurd door Enduro of Haidi.
