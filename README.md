# AlDente + macOS 26.2 Tahoe Uyku Sorunu – Kısa Rehber

Bu doküman, **MacBook Air M4 + macOS 26.2 Tahoe** üzerinde **AlDente Pro (1.36.1)** kullanırken yaşanan **uyku / kapak kapatma sorununu** ve **doğru ayarları** özetler.

---

## 🚨 Sorunun Kök Nedeni

* AlDente’de **Deşarj (Discharge)** modu aktifken:

  * macOS uykuya geçmez
  * Kapak kapatılsa bile:

    * ekran kapanmaz
    * kilitlenmez
    * sistem uyanık kalır

📌 Bunun sebebi AlDente’nin bilinçli olarak **`PreventUserIdleSystemSleep`** assertion koymasıdır.

> Bu bir macOS bug’ı veya donanım arızası **DEĞİLDİR**.

---

## 🔍 Belirti

* Menüden “Uyut” pasif / çalışmıyor
* Kapak kapatıldığında ekran açık kalıyor
* Terminal çıktısı:

```bash
pmset -g assertions
```

Şu satır **1** ise sorun vardır:

```
PreventUserIdleSystemSleep    1
```

---

## ✅ Kesin Çözüm

* **Deşarj modunu kapat**
* AlDente ayarlarında **uykuyu devre dışı bırakan seçenekleri kapat**

Sorun anında geçici çözüm:

```bash
sudo pmset sleepnow
```

---

## 🔋 ÖNERİLEN AlDente AYARLARI

### Şarj Kontrolü

* **Şarj Limiti:** `80%` ✅
* **Otomatik Deşarj:** ❌ Kapalı
* **Yelken Modu:** ❌ Kapalı
* **Isınma Koruması:** ✅ Açık

  * Maks. sıcaklık: `30–35°C`
* **Kalibrasyon Modu:** ❌ Kapalı

  * (Sadece 2–3 ayda 1 manuel)

---

### 🌙 Uyku Davranışı (EN KRİTİK KISIM)

* ❌ **Şarj sınırına kadar uykuyu devre dışı bırak** → **KAPALI OLMALI**

Bu seçenek açık olursa:

* Kapak kapatma çalışmaz
* Uyku tamamen bozulur

#### Zorunlu ve normal olanlar (dokunma):

* ✅ Kalibrasyon modu sırasında
* ✅ Kapaklı modda deşarj sırasında

---

### ⚡ Enerji Kullanımı

* **Düşük Güç Modu:** Her zaman kapalı ✅

(M4 zaten çok verimli)

---

## 🧠 Günlük Kullanım Tavsiyesi

* Mac çoğunlukla prizdeyse:

  * %80 şarj limiti ideal
* Deşarj modunu **sadece bilinçli kullandığında aç**
* İşin bitince **mutlaka kapat**

> ❗ Deşarj açık unutulursa uyku yine bozulur

---

## 🧪 Kontrol Komutu

Sorun yaşarsan kontrol et:

```bash
pmset -g assertions
```

Şu satır **0** olmalı:

```
PreventUserIdleSystemSleep    0
```

---

## 📌 Özet (TL;DR)

* ❌ Sorun macOS değil
* ❌ Donanım arızası değil
* ✅ Sebep: AlDente **Deşarj + Uyku Devre Dışı** ayarları
* ✅ Çözüm: Otomatik deşarj kapalı, uyku engelleme kapalı

---

✍️ Bu dosya GitHub için hazırdır. Unuttuğunda aç, kontrol et, devam et 👍
