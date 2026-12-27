# Blutdruck

Blutdruck-Tracker als Web-App. Läuft offline, alle Messwerte bleiben lokal auf dem Gerät. Schätzt Tagesverlauf und gewichteten Mittelwert per Gauß-Prozess. Mit Backup, CSV-Export und Arztbericht.

**Kein Medizinprodukt.** Die App stellt keine Diagnose und ersetzt keine ärztliche Beratung. Bei sehr hohen Werten mit Beschwerden wie Brustschmerz, Atemnot, Lähmung, Seh- oder Sprachstörung sofort den Notruf 112 wählen.

## Funktionen

- Geführte Messung mit Timer: 5 Minuten Ruhe, messen, 2 Minuten Pause, noch einmal messen. Auf Wunsch mit ruhiger Melodie
- Oberer und unterer Wert, Puls und Notiz erfassen
- Verlauf, geschätzter Tagesverlauf und Langzeittrend mit Unsicherheit
- Gleitender 7-Tage-Mittelwert der Morgen- und Abendmessungen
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

## Geführte Messung

Unter „Messen“ → „Geführte Messung starten“ erklärt die App zuerst, wie man richtig misst, und führt dann durch zwei Messungen. Jede Messung wird sofort gespeichert. Pausen lassen sich überspringen.

- Am Ende jeder Pause ertönt ein leiser Ton. Dafür muss die App geöffnet bleiben. Sie hält den Bildschirm an, wenn der Browser das unterstützt.
- Die Melodie wird auf dem Gerät erzeugt und läuft auch offline. Ruhige Musik kann den Blutdruck etwas senken. Damit die Werte vergleichbar bleiben, am besten immer mit oder immer ohne Melodie messen.
- Aus der Leitlinie zur Heimblutdruckmessung stammen: im Sitzen, am Oberarm, 5 Minuten Ruhe, zwei Messungen im Abstand von 1 bis 2 Minuten, morgens und abends. Die übrigen Hinweise in der App sind allgemeine Empfehlungen.

## 7-Tage-Mittel und Leitlinie

Aus den Messungen morgens (5 bis 10 Uhr) und abends (18 bis 23 Uhr) berechnet die App einen gleitenden Mittelwert:

1. Für jeden Tag wird ein Mittelwert der Morgenwerte und einer der Abendwerte gebildet.
2. Diese Mittelwerte werden über die jeweils 7 Kalendertage davor gemittelt, alle mit gleichem Gewicht.

Der Wert für einen Tag umfasst die 7 Tage davor, der Tag selbst zählt nicht mit. Der Wert für heute ist also der Mittelwert der letzten 7 vollen Tage. Messungen von heute fließen ab morgen ein. Die Kurve wird nur gezeichnet, wo mindestens 3 der 7 Tage Werte haben.

**Das sagt die Leitlinie:** Die [Nationale VersorgungsLeitlinie Hypertonie, Kurzfassung](https://www.leitlinien.de/themen/hypertonie/pdf/hypertonie-vers1-0-kurz.pdf) (Version 1.0, 2023, Tabelle 4 auf S. 8 und Tabelle 8 auf S. 14) sieht für die Heimmessung 7 Tage mit je zwei Messungen morgens und abends vor, im Abstand von 1 bis 2 Minuten. Das Ergebnis ist der Mittelwert aller Messwerte. Als erhöht gilt er ab 135/85 mmHg.

**So weicht die App davon ab:**

| | Leitlinie | App |
| --- | --- | --- |
| Berechnung | Mittelwert aller Messwerte | erst je Morgen und Abend, dann über 7 Tage |
| Messungen | je zwei morgens und abends | beliebig viele, auch nur eine |
| Lücken | nicht vorgesehen | erlaubt, die Zahl der vorhandenen Werte wird angezeigt |
| Zeitraum | eine Messreihe über 7 Tage | gleitend, für jeden Tag neu |
| Uhrzeiten | morgens und abends | 5 bis 10 und 18 bis 23 Uhr |

Bei genau zwei Messungen morgens und abends an allen 7 Tagen liefern beide Wege dasselbe Ergebnis. Fehlen Messungen oder sind es unterschiedlich viele, können sie sich unterscheiden. Ob die Zahl der Messungen der Leitlinie entspricht, zeigt die App an.

## Wie gerechnet wird

Das Modell ist ein Gauß-Prozess aus Tagesrhythmus, langsamem Trend, kurzfristigen Schwankungen (Ornstein-Uhlenbeck) und Messrauschen. Der Mittelwert wird über die geschätzte Kurve gebildet, nicht über die einzelnen Messpunkte. Viele Messungen zur selben Tageszeit verschieben ihn dadurch kaum. Er nutzt alle Messungen der letzten Zeit und gilt für 7 bis 22 Uhr.

Der Langzeittrend zeigt das geschätzte Tagesmittel über höchstens ein Jahr. Dazu vergleicht die App die letzten 30 Tage mit den 30 Tagen davor, bei weniger Daten entsprechend kürzere Zeiträume. Als Veränderung gilt nur, was größer ist als die Unsicherheit.

Die Schätzung gilt nur für Situationen, in denen gemessen wird, also zum Beispiel zu Hause und in freier Zeit. Mit weniger als etwa 20 Messungen ist sie sehr unsicher.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | die gesamte App |
| `sw.js` | Offline-Funktion |
| `icon.png` | Icon für den Home-Bildschirm |
