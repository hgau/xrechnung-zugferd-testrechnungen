# XRechnung & ZUGFeRD Testrechnungen (EN 16931 / DE)

Öffentliche Sammlung von validen und gezielt fehlerhaften E-Rechnungen (XRechnung 3.0.2 in UBL 2.1 & UN/CEFACT CII sowie ZUGFeRD / Factur-X PDF/A-3b) zum Testen von ERP-Exporten, Import-Schnittstellen und Validatoren.

## Direkt im Browser prüfen (Zero-Upload)
Alle Testdateien aus diesem Repository lassen sich ohne Installation und ohne Server-Upload lokal im Browser prüfen und visuell darstellen:
👉 **[xml-pruefer.de – Kostenloser XRechnung & ZUGFeRD Validator](https://xml-pruefer.de)**

---

## Übersicht der Testdateien

### ✅ Valide Referenzdateien

| Datei | Format / Profil | Beschreibung |
| :--- | :--- | :--- |
| `valide/xrechnung-3.0-ubl-valide.xml` | XRechnung 3.0.2 (UBL) | Vollständige, regelkonforme B2B-/Behördenrechnung |
| `valide/xrechnung-3.0-cii-valide.xml` | XRechnung 3.0.2 (CII) | Valide UN/CEFACT CII-Syntax |
| `valide/zugferd-en16931-valide.pdf` | ZUGFeRD / Factur-X | Valides PDF/A-3b inkl. eingebetteter XML |

### ❌ Fehlerhafte Testfälle (für Negativ-Tests)

| Datei | Erwarteter Fehlercode | Dokumentation & Lösung |
| :--- | :--- | :--- |
| `fehlerhaft/br-de-15-fehlende-leitweg-id.xml` | `BR-DE-15` (`BT-10`) | [Fehlende Käuferreferenz / Leitweg-ID beheben](https://xml-pruefer.de) |
| `fehlerhaft/br-co-10-positionssummen-abweichung.xml` | `BR-CO-10` (`BT-106`) | [Positionssummen- und Rundungsfehler lösen](https://xml-pruefer.de) |
| `fehlerhaft/br-co-14-umsatzsteuer-rundungsfehler.xml` | `BR-CO-14` (`BT-110`) | [Umsatzsteuer-Summenfehler korrigieren](https://xml-pruefer.de) |
| `fehlerhaft/br-de-21-falsche-spezifikationskennung.xml` | `BR-DE-21` (`BT-24`) | [Spezifikationskennung prüfen](https://xml-pruefer.de) |
