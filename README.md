# Blutdruck

Blutdruck-Tracker als Web-App. Läuft offline, alle Messwerte bleiben lokal auf dem Gerät. Schätzt Tagesverlauf und gewichteten Mittelwert per Gauß-Prozess. Mit Backup, CSV-Export und Arztbericht.

**Kein Medizinprodukt.** Die App stellt keine Diagnose und ersetzt keine ärztliche Beratung. Bei sehr hohen Werten mit Beschwerden wie Brustschmerz, Atemnot, Lähmung, Seh- oder Sprachstörung sofort den Notruf 112 wählen.

## Funktionen

- Oberer und unterer Wert, Puls und Notiz erfassen
- Verlauf, geschätzter Tagesverlauf und Langzeittrend mit Unsicherheit
- Arztbericht als PDF
- Backup (JSON) sowie Import und Export als CSV

## Die Giraffe

Giraffen haben von Natur aus einen sehr hohen Blutdruck, etwa doppelt so hoch wie Menschen. Deshalb begleitet eine Giraffe die App. Nach jeder gespeicherten Messung hebt sie zufrieden den Kopf, und sie ruht, wenn länger als drei Tage nicht gemessen wurde. Auf die Höhe der Werte reagiert sie bewusst nicht.

## Installation

1. Die Adresse der App (GitHub Pages dieses Repositorys) im Browser öffnen.
2. Im Menü des Browsers „Zum Home-Bildschirm“, „Zum Startbildschirm hinzufügen“ oder „App installieren“ wählen.
3. Die App danach immer über das Icon öffnen. Browser und abgelegte App speichern oft getrennt.

**Aktualisieren:** App öffnen, ganz schließen und noch einmal öffnen. Die Messwerte bleiben erhalten.

## Daten

Die Messwerte liegen nur im Speicher der App auf deinem Gerät. Wird die App gelöscht, sind sie weg. Deshalb unter „Mehr“ regelmäßig ein Backup sichern.

Backups, CSV-Dateien und Berichte gehören nicht in dieses öffentliche Repository.

### CSV-Import

Unter „Mehr“ → „Backup oder CSV laden“. Eine Zeile je Messung: Datum und Uhrzeit, oberer Wert, unterer Wert, Puls (optional). Trennzeichen sind Semikolon, Tab oder Komma. Bereits vorhandene Messungen werden übersprungen.

```
01.01.2026, 08:00;120;80;70
```

## Wie oft messen?

Das bleibt jedem selbst überlassen. Je regelmäßiger und je besser über den Tag verteilt gemessen wird, desto genauer wird die Auswertung. Ein gutes Beispiel ist dreimal am Tag: morgens, mittags und abends.

Die App erinnert nicht selbst. Wer möchte, legt sich dafür eine tägliche Erinnerung in einer Wecker-, Kalender- oder Erinnerungs-App an. Vorgaben einer Arztpraxis gehen vor.

## Wie gerechnet wird

Das Modell ist ein Gauß-Prozess aus Tagesrhythmus, langsamem Trend, kurzfristigen Schwankungen (Ornstein-Uhlenbeck) und Messrauschen. Der Mittelwert wird über die geschätzte Kurve gebildet, nicht über die einzelnen Messpunkte. Viele Messungen zur selben Tageszeit verschieben ihn dadurch kaum. Er nutzt alle Messungen der letzten Zeit und gilt für 7 bis 22 Uhr. Zum Vergleich zeigt die App den einfachen Mittelwert der letzten 7 Tage aus den Messungen morgens (5 bis 10 Uhr) und abends (18 bis 23 Uhr).

Der Langzeittrend zeigt das geschätzte Tagesmittel über höchstens ein Jahr. Dazu vergleicht die App die letzten 30 Tage mit den 30 Tagen davor, bei weniger Daten entsprechend kürzere Zeiträume. Als Veränderung gilt nur, was größer ist als die Unsicherheit.

Die Schätzung gilt nur für Situationen, in denen gemessen wird, also zum Beispiel zu Hause und in freier Zeit. Mit weniger als etwa 20 Messungen ist sie sehr unsicher.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | die gesamte App |
| `sw.js` | Offline-Funktion |
| `icon.png` | Icon für den Home-Bildschirm |
