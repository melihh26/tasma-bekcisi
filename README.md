# 🥛 Süt ve Çorba Taşma Bekçisi

Tencereye **yukarıdan bakan bir kamera** ile süt veya çorbanın kaynayıp taştığını **taşmadan önce** fark eden,
Python + OpenCV ile yazılmış basit bir dijital görüntü işleme projesi.

Eğitim verisi veya yapay zekâ modeli kullanılmaz; sadece klasik görüntü işleme yöntemleri kullanılır:
renk uzayı dönüşümü (HSV), eşikleme, kare farkı, morfolojik işlemler ve maskeleme.

![Adımlar](sonuclar/adimlar.png)

## Nasıl çalışır?

1. **Tencerenin yeri** bir daire olarak tanımlanır (merkez + yarıçap).
2. İki bölge oluşturulur: **iç bölge** (tencerenin tamamı) ve **uyarı halkası** (kenara yakın şerit).
3. **Hareket skoru:** Arka arkaya iki karenin farkı alınır. Kaynayan sıvıda kabarcıklar olduğu için fark büyür → `KAYNIYOR`.
4. **Kenar köpüğü skoru:** Uyarı halkasındaki pikseller içinden hem **beyaz** (HSV'de düşük doygunluk, yüksek parlaklık)
   hem de **başlangıca göre değişmiş** olanlar sayılır. Köpük kenara ulaştıysa → `TAŞMAK ÜZERE!` + sesli uyarı.
5. Anlık titremeler yanlış alarm vermesin diye son 10 karenin ortalaması kullanılır.

| Durum | Koşul |
|---|---|
| 🟢 NORMAL | hareket < %2 |
| 🟠 KAYNIYOR | hareket > %2 |
| 🔴 TAŞMAK ÜZERE | kenar köpüğü > %25 |

![Grafik](sonuclar/grafik.png)

## Kurulum

```bash
pip install -r requirements.txt
jupyter notebook
```

## Dosyalar

| Dosya | Ne yapar? |
|---|---|
| `01_kamera_ve_test_videosu.ipynb` | Kurulumu ve kamerayı test eder, deneme için yapay bir taşma videosu üretir |
| `02_kopuk_ve_hareket_analizi.ipynb` | Yöntemi adım adım resimler üzerinde gösterir |
| `03_tasma_bekcisi.ipynb` | Çalışan sistem: video/kamera üzerinde canlı tespit, alarm ve grafik |
| `sonuclar/` | Üretilen resimler ve grafikler |

Defterleri **sırayla** (01 → 02 → 03) çalıştırın. Gerçek kamera için 03. defterde `KAYNAK = 0` yapın
ve `MERKEZ`, `YARICAP` değerlerini kendi tencerenize göre ayarlayın.

## Sınırlamalar ve geliştirme fikirleri

- Kamera ve tencere sabit olmalı; tencere yeri elle girilir (`cv2.HoughCircles` ile otomatik bulunabilir).
- Buhar lensi buğulandırabilir, ocak ışığı yansıma yapabilir → eşiklerin ayarlanması gerekir.
- Alarm telefona bildirim olarak gönderilebilir (ör. Telegram botu).
