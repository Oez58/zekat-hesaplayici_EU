# ☪ Zekat Hesaplayıcı · Zekat Rechner

> **TR:** Türkiye kökenli Almanya'da yaşayan Müslümanlar için geliştirilmiş, canlı altın ve gümüş fiyatlı zekat hesaplayıcı.
>
> **DE:** Zekat-Rechner für in Deutschland lebende Muslime türkischer Herkunft – mit Live-Gold- und Silberpreisen.

---

## 🌐 Live App

**→ [zekat-hesaplayici\_EU öffnen](https://Oez58.github.io/zekat-hesaplayici_EU)**

---

## 📱 Installation als App (PWA)

**DE:** Die App kann auf Android und iPhone ohne App Store direkt auf dem Homescreen installiert werden.

**TR:** Uygulama, App Store'a gerek kalmadan Android ve iPhone ana ekranına kurulabilir.

### Android
1. Link in **Chrome** öffnen · Linki **Chrome**'da aç
2. Drei Punkte oben rechts → **"Zum Startbildschirm hinzufügen"**
3. Bestätigen → App erscheint als Icon · Onayla → Uygulama ikon olarak görünür

### iPhone (Safari)
1. Link in **Safari** öffnen · Linki **Safari**'de aç
2. Teilen-Symbol unten → **"Zum Home-Bildschirm"**
3. Bestätigen · Onayla

---

## ✨ Funktionen · Özellikler

| Funktion · Özellik | Details |
|---|---|
| 🥇 Altın – Ayar (gram) | 24, 22, 18, 14 Ayar |
| 🪙 Türk Altın Çeşitleri | Çeyrek, Yarım, Tam, Cumhuriyet, Ata, Reşat, Hamit, İkibuçuk, Beşli, Gremse |
| 🥈 Gümüş · Silber | Gram + Takı / Schmuck |
| 💶 Nakit & Banka · Bargeld & Bank | Vadesiz, Vadeli, Diğer |
| 📈 Hisse & Yatırım · Aktien & Investitionen | Hisse, Fon/ETF, Kripto |
| 🏪 Ticari Varlıklar · Geschäftsvermögen | Stok, Alacaklar, Kasa |
| 🔴 Borçlar · Schulden | Otomatik düşülür · Automatisch abgezogen |
| ⚙️ Nisap Standardı | Seçilebilir · Wählbar: Altın 87.48g / 81g, Gümüş 612.36g / 561g |
| 📡 Canlı Fiyat · Live-Preis | Otomatik güncelleme · Automatische Aktualisierung |

---

## 📡 Veri Kaynakları · Datenquellen

| Veri · Daten | Kaynak · Quelle |
|---|---|
| Altın & Gümüş · Gold & Silber (USD/Ons) | [api.gold-api.com](https://api.gold-api.com) – ücretsiz, limitsiz |
| EUR/USD Kuru · Kurs | [api.frankfurter.dev](https://api.frankfurter.dev) – Avrupa Merkez Bankası · Europäische Zentralbank (EZB) |
| EUR/gram hesaplama · Berechnung | `USD/Ons ÷ EUR/USD ÷ 31.1035` |

---

## 🧮 Hesaplama Mantığı · Berechnungslogik

```
Net Servet · Nettovermögen  =  Altın + Gümüş + Nakit + Yatırım + Ticari  −  Borçlar
Zekat                       =  Net Servet × %2.5  (Nisap aşıldığında · wenn Nisab erreicht)
```

**Nisap:**
- **Altın Nisabı:** 87.48g veya 81g saf altın değeri · Wert von 87.48g oder 81g Feingold
- **Gümüş Nisabı:** 612.36g veya 561g gümüş değeri · Wert von 612.36g oder 561g Silber

**Türk altınları · Türkische Goldmünzen (22 ayar):** `Adet × Brüt gram × 22/24 × EUR/gram`

| Altın · Münze | Brüt · Brutto | Saf altın · Feingold |
|---|---|---|
| Çeyrek | 1.754g | 1.608g |
| Yarım | 3.508g | 3.216g |
| Tam | 7.016g | 6.431g |
| Cumhuriyet / Ata / Reşat / Hamit | 7.216g | 6.615g |
| İkibuçuk / Gremse | 17.54g | 16.078g |
| Beşli | 35.08g | 32.157g |

Kaynak · Quelle: [T.C. Hazine ve Maliye Bakanlığı](https://ms.hmb.gov.tr/uploads/sites/7/2026/08/Sorularla_Cumhuriyet_Altini-c412193a82fc0317.pdf) (Hamit ve Gremse hariç · außer Hamit und Gremse: piyasa değeri · marktüblicher Wert)

---

## 📊 Google Sheets Versiyonu · Version

**DE:** Zusätzlich zur Web-App gibt es eine vollständige Google Sheets Version mit Apps Script für automatische Kurs-Aktualisierung.

**TR:** Web uygulamasına ek olarak, otomatik kur güncellemesi için Apps Script ile tam bir Google Sheets versiyonu mevcuttur.

### Apps Script Kurulumu · Einrichtung
1. Google Sheets'te · In Google Sheets: `Uzantılar → Apps Script`
2. Script kodu yapıştır · Script-Code einfügen
3. `kurulumYap` fonksiyonunu çalıştır · Funktion `kurulumYap` ausführen
4. İzin ver · Berechtigung erteilen

**Otomatik Triggerlar · Automatische Trigger:**
- ✅ Dosya açılışında · Beim Öffnen der Datei
- ✅ Saatlik arka plan · Stündlich im Hintergrund

---

## ⚠️ Önemli Not · Wichtiger Hinweis

**TR:** Bu araç yönlendirme amaçlıdır ve dini bir fetva yerine geçmez. Kesin zekat hesabı için bir din âlimine danışmanız tavsiye edilir.

**DE:** Dieses Tool dient der Orientierung und ersetzt kein religiöses Gutachten. Für eine verbindliche Zekat-Berechnung wird die Beratung durch einen Gelehrten empfohlen.

---

## 🛠️ Teknoloji · Technologie

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **PWA:** Web App Manifest
- **API:** REST/JSON – keine Anmeldung erforderlich · kayıt gerekmez
- **Hosting:** GitHub Pages

---

## 📋 Sürüm Geçmişi · Versionsverlauf

### v1.3.0 · 2026-12-29
- **Neu:** Nisap-Menge wählbar: Gold 87.48g oder 81g, Silber 612.36g oder 561g. Standard bleibt Gold 87.48g.
- Google-Sheets-Version (v6) mit denselben Münzwerten und derselben Nisap-Auswahl.

### v1.2.0 · 2026-12-29
- **Fix (Berechnung):** Münzen sind 22 Ayar, wurden aber mit dem Bruttogewicht als Feingold gerechnet (rund 9 % zu hoch). Jetzt Bruttogewicht × 22/24.
- **Fix (Berechnung):** Gremse war mit 1g hinterlegt. Korrekt sind 17.54g brutto (2,5 Tam).
- **Fix:** Ohne Kursdaten zeigte die App "Zekat Gerekmez". Jetzt erscheint "Fiyat yok" statt eines falschen Ergebnisses.
- **Fix:** `manifest.json` und Icons fehlten im Repository (404). Die App hat jetzt ein eigenes Icon.
- **Neu:** Eingaben bleiben nach dem Neuladen erhalten (nur lokal auf dem Gerät). "Sıfırla" löscht sie.
- **Neu:** Kurse werden aktualisiert, wenn die App nach über 60 Minuten wieder geöffnet wird.
- Frankfurter-Parameter auf die dokumentierte Form `base`/`symbols` umgestellt, API-Antworten werden geprüft, negative Eingaben zählen als 0, Zoomen ist erlaubt.

### v1.1.0 · 2026-07-05
- **Fix:** Frankfurter API Domain-Wechsel `.app` → `.dev` behoben. Die alte Domain leitet per 301 weiter, was den Browser-`fetch()` blockiert und die Preisaktualisierung komplett stoppte.
- Neuer Endpoint: `api.frankfurter.dev/v1/latest` (Antwortstruktur unverändert, CORS weiterhin `*`)
- Footer-Text und README Datenquelle aktualisiert

### v1.0.0
- Initiale Veröffentlichung · Initiale Version
- Live-Gold-/Silberpreise, türkische Münzarten, Nisap-Prüfung, PWA-Installation

---

*Oluşturuldu · Erstellt mit Claude · Anthropic*
