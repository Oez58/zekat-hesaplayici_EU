# 🔧 Zekat Hesaplayıcı – Technik-Dokumentation

**Live-URL:** https://Oez58.github.io/zekat-hesaplayici_EU

Diese Doku beschreibt die technische Funktionsweise für Debugging, Fehleranalyse und zukünftige Änderungen. Sie ist bewusst kompakt gehalten: nur was man braucht, um das System zu verstehen, ohne den gesamten Quellcode lesen zu müssen.

---

## 1. Aufbau

```
index.html (App, ~833 Zeilen)
├── HTML  → Eingabefelder, Karten, Layout
├── CSS   → Dark Theme, Responsive Design
└── JS    → API-Aufrufe + Berechnungslogik
manifest.json, icon-192.png, icon-512.png → PWA-Installation
```

- **Kein Framework, kein Build-Prozess, keine Abhängigkeiten**
- **Hosting:** GitHub Pages (statisch)
- **localStorage:** Eingaben liegen unter `zekat-inputs`, nur auf dem Gerät. Kurse werden nicht gespeichert

---

## 2. Datenquellen (APIs)

| Daten | Endpoint | Antwort |
|---|---|---|
| Gold USD/Ons | `https://api.gold-api.com/price/XAU` | `{ "price": 4176.10 }` |
| Silber USD/Ons | `https://api.gold-api.com/price/XAG` | `{ "price": 62.51 }` |
| EUR/USD-Kurs | `https://api.frankfurter.dev/v1/latest?base=USD&symbols=EUR` | `{ "rates": { "EUR": 0.8735 } }` |

**Wichtige Details:**
- Frankfurter liefert USD→EUR (z. B. 0.87). Code rechnet mit `1 / rate` auf EUR→USD um.
- Alle drei Calls laufen parallel via `Promise.all`.
- Schlägt ein Call fehl, schlägt alles fehl → Status-Dot wird rot, "Bağlantı hatası". Gab es vorher Kurse, wird mit diesen weitergerechnet und ihre Uhrzeit angezeigt.
- HTTP-Status und Werte (> 0) werden geprüft.
- Frankfurter v1 gilt als veraltet, läuft laut Anbieter aber weiter. Nachfolger ist v2.
- Auto-Refresh alle 60 Minuten via `setInterval`, zusätzlich beim Zurückkehren in die App (`visibilitychange`).

---

## 3. Berechnungsformeln

**Gram-Preis:**
```
eurUsd     = 1 / fxData.rates.EUR
goldEurG   = goldUSD   / eurUsd / 31.1035
silverEurG = silverUSD / eurUsd / 31.1035
```
*(1 Troy-Ons = 31.1035g)*

**Ayar-Altın (Gram-Eingabe):**
```
ayar = (a24×1 + a22×(22/24) + a18×(18/24) + a14×(14/24)) × goldEurG
```

**Türkische Münzen (Stück-Eingabe, Bruttogewicht, alle 22 Ayar):**
```
COIN_GRAMS = ceyrek 1.754 | yarim 3.508 | tam 7.016 |
             cumhuriyet, ata, resat, hamit 7.216 |
             ikibucuk 17.54 | besli 35.08 | gremse 17.54
coins = Σ(Stück × COIN_GRAMS) × (22/24) × goldEurG
```
*İkibuçuk und Beşli sind Ziynet-Gewichte. Die Sikke-Varianten (Ata) wiegen 18.04g und 36.08g.*

**Gesamtvermögen:**
```
brut = goldTotal + silver + cash + invest + business
net  = max(0, brut - schulden)
```

**Nisap-Prüfung:**
```
NISAP = gold 87.48 | gold81 81 | silver 612.36 | silver561 561   (Gramm)
nisap = gramm × (Gold ? goldEurG : silverEurG)
farz  = (net >= nisap)          // ohne Kurs: Abbruch, Anzeige "Fiyat yok"
zekat = farz ? net × 0.025 : 0
```

---

## 4. HTML-Element-IDs

Schnellreferenz für Debugging oder neue Felder:

| Kategorie | IDs |
|---|---|
| Ayar-Altın | `a24`, `a22`, `a18`, `a14` |
| Türk-Münzen | `ceyrek`, `yarim`, `tam`, `cumhuriyet`, `ata`, `resat`, `hamit`, `ikibucuk`, `besli`, `gremse` |
| Silber | `silver`, `jewelry` |
| Bargeld | `cash`, `bank1`, `bank2`, `bank3` |
| Investition | `stocks`, `funds`, `crypto`, `invest` |
| Geschäft | `biz1`, `biz2`, `biz3` |
| Schulden | `debt1`, `debt2`, `debt3`, `debt4` |
| Nisap-Auswahl | `nisapSelect` (`gold` / `gold81` / `silver` / `silver561`) |
| Status-Anzeige | `statusDot`, `lastUpdate`, `goldGramDisplay`, `silverGramDisplay`, `eurUsdDisplay` |
| Buttons | `refreshBtn` (→ `fetchPrices()`), Reset-Button (→ `resetAll()`) |

---

## 5. Bekannte Schwachstellen

| # | Schwachstelle | Auswirkung |
|---|---|---|
| 1 | Kein Offline-Modus | Ohne Internet keine Preise, keine Berechnung |
| 2 | Nur EUR | Keine andere Währung möglich |
| 3 | Kein Rate-Limit-Feedback | Wenn gold-api.com drosselt → nur "Bağlantı hatası" |

---

## 6. Versionsverlauf (Doku-spezifisch)

| Version | Datum | Änderung Doku |
|---|---|---|
| 1.3.0 | 2026-12-29 | Wählbare Nisap-Mengen |
| 1.2.0 | 2026-12-29 | Münzformel, API-Parameter, localStorage, PWA-Dateien, Schwachstellen aktualisiert |
| 1.1.0 | 2026-07-05 | Frankfurter-Endpoint `.app`→`.dev` korrigiert nach Domain-Wechsel |
| 1.0.0 | initial | Erstellung der Doku |

*Code-Änderungen siehe README.md → Versionsverlauf*

---

## 7. Wartungs-Hinweise für die AI

Wenn Code geändert wird, diese Doku **mit** aktualisieren:
- Neue API oder Endpoint? → Abschnitt 2 aktualisieren
- Neue Formel oder Logik? → Abschnitt 3 aktualisieren
- Neue HTML-ID hinzugefügt? → Abschnitt 4 ergänzen
- Neue Schwachstelle entdeckt? → Abschnitt 5 ergänzen
- Neue App-Version? → README-Versionsverlauf **und** Versionsnummer im Footer von `index.html`
- Bei jeder Doku-Änderung → Abschnitt 6 mit Version + Datum ergänzen

**Faustregel:** Doku und Code müssen immer denselben Stand haben. Veraltete Doku ist schlimmer als keine.
