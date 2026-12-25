# Blutdruck

Blutdruck-Tracker als Web-App fürs iPhone. Läuft offline, alle Messwerte bleiben lokal auf dem Gerät. Schätzt Tagesverlauf und gewichteten Mittelwert per Gauß-Prozess und plant die nächsten Messungen. Mit Backup, CSV-Export und Arztbericht.

**Kein Medizinprodukt.** Die App stellt keine Diagnose und ersetzt keine ärztliche Beratung. Bei sehr hohen Werten mit Beschwerden wie Brustschmerz, Atemnot, Lähmung, Seh- oder Sprachstörung sofort den Notruf 112 wählen.

## Funktionen

- Oberer und unterer Wert, Puls, Anlass (z. B. Stress) und Notiz erfassen
- Verlauf und geschätzter Tagesverlauf mit Unsicherheit
- Messplan: zwei feste Messungen am Tag und höchstens eine gezielte oder zufällige
- Arztbericht als PDF
- Backup (JSON) sowie Import und Export als CSV
- Vorschlag für tägliche Erinnerungszeiten, auf jedem Handy nutzbar

## iPhone und Android

Die App ist fürs iPhone gebaut. Als Web-App läuft sie auch in Chrome auf Android, ist dort aber nicht auf einem echten Gerät getestet.

| Funktion | iPhone, iPad | Android |
| --- | --- | --- |
| Messen, Verlauf, Auswertung, Messplan | ja | ja |
| Offline-Nutzung | ja | ja |
| Backup, CSV, Arztbericht als PDF | ja | ja |
| Tägliche Erinnerungen über Wecker, Kalender oder Erinnerungen-App | ja | ja |
| Erinnerungen nur zu Hause und außerhalb von Terminen (Kurzbefehle) | ja | **nein** |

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

## Erinnerungen

Eine Web-App kann ohne Server keine Erinnerungen auslösen. Deshalb übernimmt das Handy selbst das Erinnern, jeden Tag zu denselben Zeiten:

| Uhrzeit | Messung |
| --- | --- |
| 7:00 | fest, morgens |
| 10:00, 13:00, 16:00 | zusätzlich |
| 19:00 | fest, abends |

Die Messungen morgens und abends sind am wichtigsten, die dazwischen dürfen ausfallen. Werden die festen Zeiten in der App geändert, stehen die passenden Uhrzeiten unter „Mehr“ → „Erinnerungen“.

### Einfach (iPhone und Android)

Für jede Uhrzeit eine tägliche Erinnerung anlegen, zum Beispiel in der Erinnerungen-, Kalender- oder Wecker-App.

### Nur zu Hause und außerhalb von Terminen (nur iPhone und iPad)

Dieser Teil nutzt Apples Kurzbefehle-App. Die Namen der Aktionen können je nach iOS-Version leicht abweichen.

**Kurzbefehl „Blutdruck prüfen“**

1. **Netzwerkdetails abrufen**: WLAN, Netzwerkname
2. **Wenn** *Netzwerkname* ist `Name des Heim-WLANs`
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

**Automationen**

In „Kurzbefehle“ unter „Automation“ für jede Uhrzeit aus der Tabelle eine Automation **Tageszeit** anlegen: täglich, „Sofort ausführen“, Kurzbefehl „Blutdruck prüfen“.

**Testen:** Den Kurzbefehl zu Hause von Hand starten. Ohne laufenden Termin kommt die Mitteilung, mit einem laufenden Testtermin nicht.

**Es kommt keine Erinnerung?** Prüfen, ob die Automationen auf „Sofort ausführen“ stehen und Mitteilungen für „Kurzbefehle“ erlaubt sind.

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
