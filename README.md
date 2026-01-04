# Node-RED Hava Durumu İzleme Paneli

Bu Node-RED akışı; İstanbul, Ankara, İzmir ve Bursa illerinin anlık sıcaklık verilerini **Open-Meteo API** üzerinden çeken ve kullanıcı dostu bir arayüzle (Dashboard) sunan bir projedir.

## 🌤 Özellikler
* **Ücretsiz API Entegrasyonu:** Open-Meteo API sayesinde herhangi bir API anahtarı (key) gerektirmeden çalışır.
* **Görsel Göstergeler (Gauges):** Her şehir için farklı tarzlarda (Donut, Compass, Wave, Gage) sıcaklık göstergeleri içerir.
* **Manuel Güncelleme:** "Refresh" butonu ile veriler istenildiği an yenilenebilir.
* **Çoklu Çıktı Yönetimi:** Tek bir fonksiyon üzerinden koordinat eşleştirmesi yaparak verileri ilgili şehre yönlendirir.

## 🛠 Kurulum

1.  **Node-RED**'in sisteminizde kurulu olduğundan emin olun.
2.  Gerekli paletleri yükleyin:
    * `node-red-dashboard`
3.  Sağ üst köşedeki menüden **Import** (İçe Aktar) seçeneğine tıklayın.
4.  Depodaki `.json` uzantılı dosyanın içeriğini kopyalayıp kutucuğa yapıştırın.
5.  **Deploy** butonuna basarak akışı yayına alın.

## 📊 Dashboard Kullanımı

* Kullanıcı arayüzüne erişmek için tarayıcınıza şu adresi yazın: `http://localhost:1880/ui`
* **Hava Durumu** sekmesi altında şehirlerin sıcaklıklarını görebilir, "Refresh" butonuna basarak verileri manuel olarak güncelleyebilirsiniz.

## 🗺 Desteklenen Şehirler
* İstanbul (41.00°N, 28.97°E)
* Ankara (39.93°N, 32.85°E)
* İzmir (38.42°N, 27.14°E)
* Bursa (40.18°N, 29.06°E)

---
Node-RED ve Open-Meteo API ile hazırlanmıştır. 🌦
