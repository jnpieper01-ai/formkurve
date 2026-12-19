# Formkurve

**App öffnen:** https://jnpieper01-ai.github.io/formkurve/

Trainings-App für einen 15-Wochen-Plan (Bankdrücken plus Laufen, Rad und optional Kraulen) mit Verlauf, Bestwerten und Analyse. Läuft im Browser, auf dem iPhone auch als App auf dem Home-Bildschirm.

**Deine Daten bleiben auf deinem Gerät.** Es gibt keinen Server und kein Konto. Alles, was du einträgst oder importierst, speichert der Browser auf deinem Gerät. Jede Person, die den Link öffnet, hat ihre eigenen, leeren Daten.

## Loslegen
1. Link in Safari öffnen.
2. Teilen-Symbol → „Zum Home-Bildschirm“. Ab jetzt Formkurve immer über das Symbol öffnen.
3. Profil → „Plan einrichten“: Fokusübungen mit 1RM und Tagen, Ergänzungsübungen je Gym-Tag, Ausdauer-Einheiten mit Sportart, Art und Tag, dazu HF max und Ruhepuls (FTP und 5-km-Zeit sind optional).
4. Profil → „Daten importieren“: Krafttraining, Ausdauer, Gewicht und Erholung. Die App erkennt selbst, was in einer Datei steht, und zeigt dir Schritt für Schritt, wo du die Dateien findest.

## Wichtig zum Speicher
- iPhone und Mac haben getrennte Daten. Die App auf dem Home-Bildschirm hat außerdem einen eigenen Speicher, getrennt von Safari.
- Profil → „Sicherung speichern“ legt eine Datei mit allen Daten ab (zum Beispiel in iCloud Drive). Mit „Sicherung einspielen“ holst du sie auf einem anderen Gerät oder nach einem Browser-Reset zurück.
- Ohne Netz startet die App mit der zuletzt geladenen Version.

## Funktionen
- **Plan:** 15 Wochen in drei Blöcken (vier Aufbauwochen plus Deload), Woche 15 Taper und Test. Jede Fokusübung bekommt Top-Satz und Back-offs als Gewichtsbereich aus dem 1RM, Schema wählbar (Maximalkraft, Volumen, Kraft-Variante). Nach jedem Block „Break it down“ mit neuem 1RM je Fokusübung.
- **Workout:** Einheiten der Planwoche mit Zielgewichten, Ausdauer mit Puls-, Watt- und Pace-Vorgaben. Ausdauer-Einheiten: Locker (Zone 2), Lang, Schlüsseleinheit (Wechsel aus Tests, Intervallen und langen Einheiten, höchstens eine harte Einheit pro Woche).
- **Verlauf:** alle Einheiten mit Suche, Datumsbereich, Sortierung und Filter nach Sportart oder Übung. Unter „Übungen“ für jede Kraftübung Einheiten, Sätze, Wiederholungen, Volumen und die Bestwerte für 1 bis 12 Wiederholungen mit Datum; für Laufen und Rad Bestwerte nach Distanz, Dauer, Watt und Puls.
- **Analyse:** Kraft, Ausdauer, Gewicht und Erholung als Verlauf, oben die Datenquellen mit Stand und Import-Knopf.
- **Profil:** Kerndaten, Fortschritt zum Bank-Ziel, Planwerte, „Break it down“ nach jedem Block, Importe und Sicherung.

## Importformate
- Krafttraining: CSV-Export von Trainings-Apps (Spalten wie Datum, Übung, Gewicht, Wiederholungen; Satztyp und RPE optional).
- Ausdauer: CSV-Liste der Aktivitäten aus Uhren- oder Sport-Apps, einzelne Aktivitätsdateien (.fit, .gpx, .tcx, auch .gz oder als ZIP), Gesundheitsexport des iPhones (export.zip oder export.xml).
- Gewicht: CSV mit Datum und Gewicht (Körperfett optional), auch aus dem Gesundheitsexport.
- Erholung: Gesundheitsexport oder CSV mit Datum und Ruhepuls, HRV, Schlaf oder VO2max.

## Technik
- Eine HTML-Datei (`index.html`) ohne Build-Schritt. Speicher: IndexedDB im Browser. `sw.js` macht die App offline nutzbar (immer zuerst die neueste Version aus dem Netz).
- Hosting über GitHub Pages: Einstellungen → Pages → „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
- Änderungen: neue `index.html` hochladen. Der Link bleibt gleich, die Daten auf den Geräten bleiben erhalten.
- Keine persönlichen Daten in dieses Repository legen. Sicherungsdateien (`formkurve-sicherung-*.json`) gehören nicht hierher.
