# Vakit

[![Latest Release](https://img.shields.io/github/v/release/kadircanak-collab/Vakit?color=10B981&label=S%C3%BCr%C3%BCm)](https://github.com/kadircanak-collab/Vakit/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20%7C%20HarmonyOS%20Lite-0E1924)](https://github.com/kadircanak-collab/Vakit/releases)
[![License: MIT](https://img.shields.io/badge/Lisans-MIT-F59E0B.svg)](LICENSE)

**Vakit**; tamamen reklamsız, takipçisiz, açık kaynaklı ve sıfıra yakın pil tüketimi hedefiyle geliştirilmiş modern bir **Namaz Vakitleri** uygulamasıdır. Android akıllı telefonlar ve **Huawei Watch Fit / GT serisi (HarmonyOS Lite Wearable)** akıllı saatler için tasarlanmıştır.

---

## Öne Çıkan Özellikler

### Android Uygulaması
- **Diyanet Uyumlu Yıllık Veri (81 İl & Tüm İlçeler):** Seçtiğiniz il ve ilçelerin 1 tam yıllık namaz vakti verisi tek seferde indirilir ve cihazda çevrimdışı olarak saklanır. İnternet erişimi olmadığında Diyanet hesaplama parametreleriyle kalibre edilmiş çevrimdışı astronomik hesaplayıcı otomatik devreye girer.
- **Sıfıra Yakın Pil Tüketimi:** Sürekli çalışan arka plan servisi (`Foreground Service`) veya GPS taraması kullanmaz. Yalnızca Android'in yerleşik `AlarmManager` mekanizmasıyla vakit geçişlerinde birkaç milisaniyeliğine uyanır.
- **Özelleştirilebilir Bildirimler & Ön Uyarı:**
  - `İmsak, Güneş, Öğle, İkindi, Akşam, Yatsı` vakitlerinin her biri için bağımsız vakit bildirimi açma/kapatma.
  - İsteğe bağlı **Ön Uyarı Bildirimi** (10, 15, 20, 30 veya 45 dakika önce) ve ön uyarı için ayrı vakit seçimi.
- **Ana Ekran Widget'ı & Bildirim Ekranı Kartı:**
  - İsteğe bağlı 4×2 koyu tema Ana Ekran Widget'ı.
  - İsteğe bağlı sessiz Bildirim Çekmecesi özet kartı.
  - Her iki bileşen de geri sayım için Android sisteminin yerleşik `Chronometer` bileşenini kullanır; uygulama CPU'sunu uyandırmaz.
- **Dini Günler & Geceler Takvimi:** Resmi Diyanet takvimine göre Kandiller (Regaib, Miraç, Berat, Kadir, Mevlid), Ramazan ve Kurban Bayramları (+ Arefe), Üç Aylar, Hicri Yılbaşı ve Aşure Günü listesi ile yaklaşan gün geri sayımı.
- **Otomatik Yenileme & Sürüm Kontrolü:** Yalnızca uygulama açıldığında (en fazla 12 saatte bir) yıl değişimi için vakit verilerini ve GitHub Releases üzerinden yeni uygulama sürümlerini denetler.

### Akıllı Saat Uygulaması (Huawei Watch Fit / GT — Lite Wearable)
- **Tamamen Çevrimdışı Çalışma:** Bluetooth bağlantısı kopsa bile saat kendi yerel hafızasındaki verilerle çalışmaya devam eder (81 il yerleşik + telefondan aktarılan yıllık `VKT1` Diyanet verisi desteği).
- **AMOLED Dostu Arayüz:** Saf siyah (`#000000`) zemin üzerinde tek bakışta kalan süre, günün 6 vakti, yarının vakitleri ve Hicri tarih.
- **Ultra Hafif:** Kapalıyken 0 RAM / 0 CPU tüketimi; yalnızca birkaç yüz KB paket boyutu.
- **Akıllı Saat Bildirimleri:** Bluetooth bağlıyken Android uygulamasının ürettiği vakit ve ön uyarı bildirimleri Huawei Sağlık (Health) üzerinden saate otomatik iletilir.

---

## Kurulum

### Android
1. [Releases](https://github.com/kadircanak-collab/Vakit/releases/latest) sayfasından en güncel **`Vakit-vX.Y.Z.apk`** dosyasını indirin ve kurun.
2. **Şehir & Saat** sekmesinden istediğiniz il ve ilçeyi ekleyerek yıllık Diyanet verisini indirin.
3. **Ayarlar** sekmesinden bildirim, ön uyarı, bildirim çekmecesi kartı ve widget tercihlerinizi yapın.

### Huawei Akıllı Saat Bildirim Entegrasyonu
1. Telefonunuzda **Huawei Sağlık (Health)** uygulamasını açın.
2. **Cihazlar → Saatiniz → Bildirimler** menüsüne girin ve **Vakit** anahtarını etkinleştirin.
3. Vakit uygulamasındaki **Test Et** butonuyla saatinize gelen bildirimi doğrulayabilirsiniz.

> **İpucu (Watch Fit / GT):** Saat uygulamasını kurduktan sonra saat ayarlarından **Alt Düğme (Down button)** kısayoluna **Vakit** uygulamasını atayarak tek tuşla anında vakitlere ulaşabilirsiniz.

---

## Gizlilik & Pil İlkeleri

- **Reklam Yok:** Hiçbir reklam ağı veya analiz SDK'sı içermez.
- **Konum Takibi Yok:** GPS izni istemez; kullanıcı il/ilçe seçimini kendisi yapar.
- **Kişisel Veri Toplama Yok:** Tüm tercihler ve yıllık vakit tabloları yalnızca cihazınızda saklanır.

---

## Teknik Altyapı

- **Android:** Kotlin, Jetpack Compose (Material 3), OkHttp, Gson, `AlarmManager`, `AppWidgetProvider`
- **Wearable:** HarmonyOS Lite Wearable (HML, CSS, JS, Hvigor)
- **Veri Formatı:** Düşük bellekli saatler için sabit uzunluklu `VKT1` kompakt yıllık veri formatı (~8.7 KB / şehir)

---

## Sorumluluk Reddi & Veri Kaynağı

Namaz vakitleri ve dini gün tarihleri T.C. Diyanet İşleri Başkanlığı takvim verileri esas alınarak sunulmaktadır. Çevrimdışı hesaplama modu internet erişimi bulunmadığında yedek olarak devreye girer ve resmi takvimle ±1–2 dakika farklılık gösterebilir.

---

## Lisans

Bu proje **MIT Lisansı** altında açık kaynak olarak sunulmaktadır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.
