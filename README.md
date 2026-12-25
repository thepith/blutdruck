# Blutdruck

Blutdruck-Tracker als Web-App fürs iPhone. Läuft offline, alle Messwerte bleiben lokal auf dem Gerät. Schätzt Tagesverlauf und gewichteten Mittelwert per Gauß-Prozess und zeigt die nächste geplante Messung. Mit Backup, CSV-Export und Arztbericht.

**Kein Medizinprodukt.** Die App stellt keine Diagnose und ersetzt keine ärztliche Beratung. Bei sehr hohen Werten mit Beschwerden wie Brustschmerz, Atemnot, Lähmung, Seh- oder Sprachstörung sofort den Notruf 112 wählen.

## Funktionen

- Oberer und unterer Wert, Puls, Anlass (z. B. Stress) und Notiz erfassen
- Verlauf und geschätzter Tagesverlauf mit Unsicherheit
- Drei geplante Messungen am Tag: morgens, mittags und abends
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

Eine Web-App kann ohne Server keine Erinnerungen auslösen. Deshalb übernimmt das Handy selbst das Erinnern. Für jede Uhrzeit eine tägliche Erinnerung anlegen, zum Beispiel in der Erinnerungen-, Kalender- oder Wecker-App:

| Uhrzeit | Messung |
| --- | --- |
| 7:00 | morgens |
| 13:00 | mittags |
| 19:00 | abends |

Die Zeiten lassen sich in der App unter „Mehr“ → „Messplan“ ändern. Die Erinnerungen auf dem Handy müssen dann von Hand angepasst werden.

## Wie gerechnet wird

Das Modell ist ein Gauß-Prozess aus Tagesrhythmus, langsamem Trend, kurzfristigen Schwankungen (Ornstein-Uhlenbeck), Einfluss des Anlasses und Messrauschen. Der Mittelwert wird über die geschätzte Kurve gebildet, nicht über die einzelnen Messpunkte. Viele Messungen zur selben Tageszeit verschieben ihn dadurch kaum. Er nutzt alle Messungen, auch spontane und importierte. Zum Vergleich zeigt die App den einfachen Mittelwert der geplanten Messungen morgens und abends aus den letzten 7 Tagen.

Wie oft Anlässe wie Stress vorkommen, schätzt die App aus den geplanten Messungen. Spontane Messungen zählen dafür nicht, weil sie oft gerade wegen eines Anlasses gemacht werden.

Die Schätzung gilt nur für Situationen, in denen gemessen wird, also zum Beispiel zu Hause und in freier Zeit. Mit weniger als etwa 20 Messungen ist sie sehr unsicher.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | die gesamte App |
| `sw.js` | Offline-Funktion |
| `icon.png` | Icon für den Home-Bildschirm |
