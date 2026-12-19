# Formkurve

**App öffnen:** https://jnpieper01-ai.github.io/formkurve/

Trainings-App für einen 15-Wochen-Plan (Bankdrücken plus Laufen, Rad und optional Kraulen) mit Verlauf, Bestwerten und Analyse. Läuft im Browser, auf dem iPhone auch als App auf dem Home-Bildschirm.

**Deine Daten bleiben auf deinem Gerät.** Es gibt keinen Server und kein Konto. Alles, was du einträgst oder importierst, speichert der Browser auf deinem Gerät. Jede Person, die den Link öffnet, hat ihre eigenen, leeren Daten.

## Loslegen
1. Link in Safari öffnen.
2. Teilen-Symbol → „Zum Home-Bildschirm“. Ab jetzt Formkurve immer über das Symbol öffnen.
3. Profil → „Plan einrichten“: Startdatum, Bank-1RM und -Ziel, HF max und Ruhepuls eintragen (FTP und 5-km-Zeit sind optional).
4. Profil → „Daten importieren“: Strong (Krafttraining), Apple Health (Ausdauer und Erholung), Withings (Gewicht). Die App zeigt dir Schritt für Schritt, wo du die Dateien findest.

## Wichtig zum Speicher
- iPhone und Mac haben getrennte Daten. Die App auf dem Home-Bildschirm hat außerdem einen eigenen Speicher, getrennt von Safari.
- Profil → „Sicherung speichern“ legt eine Datei mit allen Daten ab (zum Beispiel in iCloud Drive). Mit „Sicherung einspielen“ holst du sie auf einem anderen Gerät oder nach einem Browser-Reset zurück.
- Ohne Netz startet die App mit der zuletzt geladenen Version.

## Funktionen
- **Workout:** Einheiten der Planwoche. Gym A (Wettkampfbank), Gym B (Beine und Larsen Press), Gym C (Tempo-Bank eng) mit Zielgewichten als Range, Laufen (Mo, Sa) und Rad (Di, So) mit Puls-, Watt- und Pace-Vorgaben.
- **Verlauf:** alle Einheiten mit Suche, Datumsbereich, Sortierung und Filter nach Sportart oder Übung. Unter „Übungen“ für jede Kraftübung Einheiten, Sätze, Wiederholungen, Volumen und die Bestwerte für 1 bis 12 Wiederholungen mit Datum; für Laufen und Rad Bestwerte nach Distanz, Dauer, Watt und Puls.
- **Analyse:** Kraft, Ausdauer, Gewicht und Erholung als Verlauf, oben die Datenquellen mit Stand und Import-Knopf.
- **Profil:** Kerndaten, Fortschritt zum Bank-Ziel, Planwerte, „Break it down“ nach jedem Block, Importe und Sicherung.

## Technik
- Eine HTML-Datei (`index.html`) ohne Build-Schritt. Speicher: IndexedDB im Browser. `sw.js` macht die App offline nutzbar (immer zuerst die neueste Version aus dem Netz).
- Hosting über GitHub Pages: Einstellungen → Pages → „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
- Änderungen: neue `index.html` hochladen. Der Link bleibt gleich, die Daten auf den Geräten bleiben erhalten.
- Keine persönlichen Daten in dieses Repository legen. Sicherungsdateien (`formkurve-sicherung-*.json`) gehören nicht hierher.
