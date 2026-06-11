# POV Karar Çarkı 🎡

18-24 yaşın gerçek krizleri için karar mekanizması. TikTok screen-record'a hazır.

## Senaryolar

- **Ona Yazmalı mıyım?** — Ego vs kalp çatışması
- **Saçımı boyatmalı mıyım?** — Kimlik krizi klasiği
- **Story'sine yanıt vereyim mi?** — Dijital sosyal anksiyete
- **Bu işi bıraksam mı?** — Varoluşsal kriz

## Çalıştır

Sadece `index.html` dosyasını tarayıcıda aç. Bağımlılık yok, build yok.

```bash
open index.html
```

## Özellikler

- CSS/JS tabanlı smooth rotasyon animasyonu
- Web Audio API ile gerçek çark sesi (tick + kazanma jingle)
- Senaryo başına 8 beklenmedik seçenek
- Karanlık tema, gradient çark dilimleri
- Mobil uyumlu — telefonda screen record için ideal

## Katkı

Yeni senaryo eklemek için `index.html` içindeki `SCENARIOS` objesine yeni bir key-value çifti ekle:

```js
"Soru buraya": [
  { label: "Seçenek\nmetni", emoji: "🎯", sub: "Açıklama cümlesi." },
  // ...8 seçenek
]
```
