# Blutdruck

Blutdruck-Tracker als Web-App fürs iPhone. Läuft offline, alle Messwerte bleiben lokal auf dem Gerät. Schätzt Tagesverlauf und gewichteten Mittelwert per Gauß-Prozess und plant die nächsten Messungen. Mit Backup, CSV-Export und Arztbericht.

**Kein Medizinprodukt.** Die App stellt keine Diagnose und ersetzt keine ärztliche Beratung. Bei sehr hohen Werten mit Beschwerden wie Brustschmerz, Atemnot, Lähmung, Seh- oder Sprachstörung sofort den Notruf 112 wählen.

## Funktionen

- Oberer und unterer Wert, Puls, Anlass (z. B. Stress) und Notiz erfassen
- Verlauf und geschätzter Tagesverlauf mit Unsicherheit
- Messplan: zwei feste Messungen am Tag und höchstens eine gezielte oder zufällige
- Arztbericht als PDF
- Backup (JSON) sowie Import und Export als CSV
- Erinnerungen über die Kurzbefehle-App, nur im Heim-WLAN und außerhalb von Terminen (**nur iPhone und iPad**)

## iPhone und Android

Die App ist fürs iPhone gebaut. Als Web-App läuft sie auch in Chrome auf Android, dort aber ohne Erinnerungen. Auf einem Android-Gerät ist sie nicht getestet.

| Funktion | iPhone, iPad | Android |
| --- | --- | --- |
| Messen, Verlauf, Auswertung, Messplan | ja | ja |
| Offline-Nutzung | ja | ja |
| Backup, CSV, Arztbericht als PDF | ja | ja |
| Erinnerungen über Kurzbefehle, mit WLAN- und Kalenderprüfung | ja | **nein** |

## Installation (iPhone)

1. Die Adresse der App (GitHub Pages dieses Repositorys) in Safari öffnen.
2. „Teilen“ → „Zum Home-Bildschirm“ wählen.
3. Die App nur noch über das Icon öffnen. Safari und die abgelegte App speichern getrennt.

**Aktualisieren:** App öffnen, ganz schließen und noch einmal öffnen. Die Messwerte bleiben erhalten.

## Daten

Die Messwerte liegen nur im Speicher der App auf deinem Gerät. Wird die App gelöscht, sind sie weg. Deshalb unter „Mehr“ regelmäßig ein Backup sichern.

Backups, CSV-Dateien und Berichte gehören nicht in dieses öffentliche Repository.

### CSV-Import

Unter „Mehr“ → „Backup oder CSV laden“. Eine Zeile je Messung: Datum und Uhrzeit, oberer Wert, unterer Wert, Puls (optional). Trennzeichen sind Semikolon, Tab oder Komma. Bereits vorhandene Messungen werden übersprungen.

```
01.01.2026, 08:00;120;80;70
```

## Erinnerungen mit Kurzbefehlen

**Nur iPhone und iPad.** Dieser Teil nutzt Apples Kurzbefehle-App, die es auf Android nicht gibt.

Die Web-App kann selbst keine Erinnerungen auslösen. Sie übergibt deshalb eine Liste erlaubter Stunden an einen Kurzbefehl. Ein zweiter Kurzbefehl prüft zu festen Uhrzeiten, ob eine Messung ansteht.

Die Namen der Aktionen können je nach iOS-Version leicht abweichen.

### 1. Kurzbefehl „Blutdruck planen“

Der Name muss genau so lauten, weil die App ihn darüber aufruft.

1. **Datei sichern**
   - Datei: **Kurzbefehleingabe**
   - Nach Speicherort fragen: **aus**
   - Ordner: „Shortcuts“ bzw. „Kurzbefehle“ in iCloud Drive
   - Unterpfad: `blutdruck.txt`
   - Überschreiben, falls vorhanden: **an**

### 2. Kurzbefehl „Blutdruck prüfen“

1. **Datum**: Aktuelles Datum
2. **Datum formatieren**: Variable **Datum**, Format „Eigenes“, `yyyyMMddHH`
3. **Datei aus Ordner abrufen**: derselbe Ordner, Pfad `blutdruck.txt`
4. **Text**: nur die Variable **Datei**
5. **Netzwerkdetails abrufen**: WLAN, Netzwerkname
6. **Wenn** *Text* enthält *Formatiertes Datum*
   1. **Wenn** *Netzwerkname* ist `Name des Heim-WLANs`
      1. **Datum anpassen**: 12 Stunden vom Aktuellen Datum subtrahieren
      2. **Datum anpassen**: 15 Minuten zum Aktuellen Datum addieren
      3. **Kalenderereignisse suchen**, alle Filter müssen zutreffen:
         - Startdatum ist zwischen dem Ergebnis aus 1 und dem Ergebnis aus 2
         - Enddatum ist in den nächsten 1 Tag
         - Ganztägig: Nein
      4. **Zählen**: Objekte in den gefundenen Kalenderereignissen
      5. **Wenn** *Anzahl* ist `0`
         1. **Mitteilung anzeigen**: „Zeit, den Blutdruck zu messen“

Damit bleibt die Erinnerung während eines Termins und in den 15 Minuten davor aus. Ganztägige Termine und Termine, die vor mehr als 12 Stunden begonnen haben, werden nicht beachtet.

### 3. App verbinden

1. In der App unter „Mehr“ den Schalter „Kurzbefehl ‚Blutdruck planen‘ verwenden“ einschalten.
2. Unter „Messen“ auf „Zeiten an Kurzbefehl übergeben“ tippen und die Nachfragen erlauben.
3. Zur Kontrolle in „Dateien“ die `blutdruck.txt` öffnen. Sie enthält zehnstellige Zahlen im Format JJJJMMTTHH, durch Kommas getrennt.

**Nach jeder Messung erneut übergeben.** Sonst erinnert der Kurzbefehl für dieselbe Messzeit noch einmal. Die festen Zeiten reichen 14 Tage voraus, die Zusatzmessung nur bis zum nächsten Tag.

### 4. Automationen

In „Kurzbefehle“ unter „Automation“ für jede Uhrzeit eine Automation **Tageszeit** anlegen: täglich, „Sofort ausführen“, Kurzbefehl „Blutdruck prüfen“.

| Uhrzeit | Zweck |
| --- | --- |
| 7:05, 8:05 | feste Messung morgens |
| 10:05, 12:05, 14:05, 16:05 | Zusatzmessung |
| 19:05, 20:05 | feste Messung abends |

Dazu eine Automation **WLAN** für das Heimnetz, ebenfalls mit „Sofort ausführen“. Sie erinnert, wenn man während einer Messzeit nach Hause kommt.

Die Uhrzeiten passen zu den Voreinstellungen (feste Messungen um 7 und 19 Uhr). Werden sie in der App geändert, müssen die Automationen angepasst werden.

### Testen

1. In „Blutdruck prüfen“ das erste „Wenn“ von *enthält* auf *enthält nicht* stellen.
2. Den Kurzbefehl außerhalb einer Messzeit zu Hause starten. Ohne laufenden Termin muss die Mitteilung kommen, mit einem laufenden Testtermin nicht.
3. Danach wieder auf *enthält* zurückstellen.

### Fehlerbehebung

| Problem | Lösung |
| --- | --- |
| „Keine Konvertierung von Text in Datum“ | In „Datum formatieren“ muss die Variable **Datum** stehen, kein getippter Text. Im ersten „Wenn“ steht links **Text**, nicht das Datum. |
| `blutdruck.txt` enthält geschweifte Klammern | Es läuft noch eine alte App-Version. App schließen, neu öffnen und Zeiten erneut übergeben. |
| Erinnerung kommt doppelt | Das WLAN hat sich während der Messzeit neu verbunden. Nach der Messung die Zeiten übergeben. |
| Gar keine Erinnerung | Prüfen, ob die Automationen auf „Sofort ausführen“ stehen und Mitteilungen für „Kurzbefehle“ erlaubt sind. |

## Wie gerechnet wird

Das Modell ist ein Gauß-Prozess aus Tagesrhythmus, langsamem Trend, kurzfristigen Schwankungen (Ornstein-Uhlenbeck), Einfluss des Anlasses und Messrauschen. Der Mittelwert wird über die geschätzte Kurve gebildet, nicht über die einzelnen Messpunkte. Viele Messungen zur selben Tageszeit verschieben ihn dadurch kaum.

Gezielte Messungen legt die App dorthin, wo die Schätzung unsicher ist und hohe Werte wahrscheinlich sind. Etwa ein Drittel der Zusatzmessungen wird zufällig gewählt.

Die Schätzung gilt nur für Situationen, in denen gemessen wird, also zum Beispiel zu Hause und in freier Zeit. Mit weniger als etwa 20 Messungen ist sie sehr unsicher.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | die gesamte App |
| `sw.js` | Offline-Funktion |
| `icon.png` | Icon für den Home-Bildschirm |
