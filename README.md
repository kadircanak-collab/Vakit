# Vakit

[![Latest Release](https://img.shields.io/github/v/release/kadircanak-collab/Vakit?color=10B981&label=S%C3%BCr%C3%BCm)](https://github.com/kadircanak-collab/Vakit/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-0E1924)](https://github.com/kadircanak-collab/Vakit/releases)
[![License: MIT](https://img.shields.io/badge/Lisans-MIT-F59E0B.svg)](LICENSE)

**Vakit**; tamamen reklamsız, takipçisiz, açık kaynaklı ve sıfıra yakın pil tüketimi hedefiyle geliştirilmiş modern bir **Android Namaz Vakitleri** uygulamasıdır.

---

## Öne Çıkan Özellikler

- **Diyanet Uyumlu Yıllık Veri (81 İl & Tüm İlçeler):** Seçtiğiniz il ve ilçelerin 1 tam yıllık namaz vakti verisi tek seferde indirilir ve cihazda çevrimdışı olarak saklanır. İnternet erişimi olmadığında Diyanet hesaplama parametreleriyle kalibre edilmiş çevrimdışı astronomik hesaplayıcı otomatik devreye girer.
- **Sıfıra Yakın Pil Tüketimi:** Sürekli çalışan arka plan servisi (`Foreground Service`) veya GPS taraması kullanmaz. Yalnızca Android'in yerleşik `AlarmManager` mekanizmasıyla vakit geçişlerinde birkaç milisaniyeliğine uyanır.
- **Sade Seçmeli Kutucuklarla Vakit Bildirimleri, 5 Türk Makamı & Meşhur Müezzinler:**
  - `İmsak, Güneş, Öğle, İkindi, Akşam, Yatsı` vakitlerinin her biri için tek kartta **işaret kutucuğu (checkbox)** ile kolay seçim; ana ekranda vakit özelinde küçük rozetler (`15 dk önce`, `Sabah +30 dk`, `Kuşluk +45 dk`).
  - **Vakit Özelinde Bağımsız Ön Bildirim & Vakit Bildirimi:** Her vakit için ayrı ayrı **Ön bildirim** (`5`, `10`, `15`, `20`, `30`, `45 dk` veya `Özel`) ve/veya **Vakit bildirimi** (`-15`, `-10`, `-5`, `Tam`, `+5`, `+10`, `+15`, İmsak'ta `+30 Sabah`, Güneş'te `+45 Kuşluk` veya `Özel`) seçilebilir. Sadece ön bildirim ya da sadece vakit bildirimi almak mümkündür.
  - **5 Klasik Türk Ezan Makamı + 6 Meşhur Müezzin (%100 Çevrimdışı):** Tek dokunuşla **Klasik 5 Makam** (`Sabah: Saba`, `Öğle: Uşşak`, `İkindi: Rast`, `Akşam: Segah`, `Yatsı: Hicaz`) atayabilir veya her vakit için 5 Türk makamı, 6 meşhur müezzin (**Mekke • Şeyh Ali Ahmed Molla**, **Medine • Şeyh İsam Buhari**, **Kudüs • Mescid-i Aksa / Naci Kazzaz**, **Kahire • Şeyh Abdülbasit Abdüssamed**, **Şeyh Nasır El-Katami**, **Şeyh Mişari Raşid El-Afasi**), dahili huzur tınısı ya da cihazınızdaki özel MP3/M4A dosyasını seçmeden önce dinleyerek belirleyebilirsiniz.
  - **Seçilebilir Çalma Süresi:** `5 sn`, `10 sn`, `15 sn`, `30 sn`, `60 sn` veya ezan modunda `Tamamı`; bildirim üzerinden tek dokunuşla **"Sesi Durdur"** aksiyonu ve canlı önizleme.
  - **Vakit ve Ön Uyarı İçin Bağımsız Ses Tercihi:** Vakit girdiğinde çalacak ses ile ön uyarıda çalacak ses, mod, alarm/müezzin ve çalma süresi tamamen birbirinden bağımsız ayarlanabilir.
- **Ana Ekran Widget'ı & Bildirim Ekranı Kartı:**
  - İsteğe bağlı 4×2 koyu tema Ana Ekran Widget'ı.
  - İsteğe bağlı sessiz Bildirim Çekmecesi özet kartı.
  - Her iki bileşen de geri sayım için Android sisteminin yerleşik `Chronometer` bileşenini kullanır; uygulama CPU'sunu uyandırmaz.
- **Kıble Pusulası (Seçili İl veya İsteğe Bağlı Konum):** Gerçek Kuzey (manyetik sapma) düzeltmeli akıcı pusula arayüzü, Kabe uzaklığı ve hizalanma titreşimi. Varsayılan olarak seçili ilinizin koordinatlarını kullanır (konum izni istemez); isterseniz tek dokunuşla anlık GPS konumuna geçebilirsiniz. Pusula sensörü yalnızca Kıble sekmesi açıkken çalışır.
- **Dini Günler & Geceler Takvimi:** Resmi Diyanet takvimine göre Kandiller (Regaib, Miraç, Berat, Kadir, Mevlid), Ramazan ve Kurban Bayramları (+ Arefe), Üç Aylar, Hicri Yılbaşı ve Aşure Günü listesi ile yaklaşan gün geri sayımı.
- **Otomatik Yenileme & Sürüm Kontrolü:** Yalnızca uygulama açıldığında (en fazla 12 saatte bir) yıl değişimi için vakit verilerini ve GitHub Releases üzerinden yeni uygulama sürümlerini denetler.

---

## Kurulum

1. [Releases](https://github.com/kadircanak-collab/Vakit/releases/latest) sayfasından en güncel **`Vakit-vX.Y.Z.apk`** dosyasını indirin ve kurun.
2. **Şehirler** sekmesinden istediğiniz il ve ilçeyi ekleyerek yıllık Diyanet verisini indirin.
3. **Ayarlar** sekmesinden bildirim, ön uyarı, bildirim çekmecesi kartı ve widget tercihlerinizi yapın.

---

## Gizlilik & Pil İlkeleri

- **Reklam Yok:** Hiçbir reklam ağı veya analiz SDK'sı içermez.
- **Konum Takibi Yok:** Varsayılan olarak GPS izni istemez; konum izni yalnızca kullanıcı Kıble sekmesinde isteğe bağlı "Konumum (GPS)" seçeneğini seçerse tek seferlik ön plan okuması için talep edilir (arka plan konum erişimi yoktur).
- **Kişisel Veri Toplama Yok:** Tüm tercihler ve yıllık vakit tabloları yalnızca cihazınızda saklanır.
- **Güvenlik:** Ayrıntılı güvenlik mimarisi ve APK doğrulama sertifika parmak izi için [SECURITY.md](SECURITY.md) dosyasına bakın.

---

## Teknik Altyapı

- **Platform:** Android 8.0+ (API 26–35)
- **Teknolojiler:** Kotlin, Jetpack Compose (Material 3), OkHttp (TLS 1.2/1.3), Gson, `AlarmManager`, `AppWidgetProvider`, R8

---

## Sorumluluk Reddi & Veri Kaynağı

Namaz vakitleri ve dini gün tarihleri T.C. Diyanet İşleri Başkanlığı takvim verileri esas alınarak sunulmaktadır. Çevrimdışı hesaplama modu internet erişimi bulunmadığında yedek olarak devreye girer ve resmi takvimle ±1–2 dakika farklılık gösterebilir.

---

## Lisans

Bu proje **MIT Lisansı** altında açık kaynak olarak sunulmaktadır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.
