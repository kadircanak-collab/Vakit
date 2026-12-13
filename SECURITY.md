# Güvenlik Politikası (Security Policy)

**Vakit**, gizlilik ve en az yetki (*Principle of Least Privilege*) ilkeleriyle geliştirilen açık kaynaklı bir namaz vakti uygulamasıdır.

## Güvenlik Mimarisi

- **Sadece HTTPS (TLS 1.2 / 1.3):** `network_security_config.xml` ve `usesCleartextTraffic="false"` ile şifresiz tüm HTTP trafiği engellenir; yalnızca işletim sisteminin güvendiği kök sertifikalar kabul edilir.
- **İzin Verilen Sunucular (Host Allowlist):** Uygulama yalnızca namaz vakitleri için `ezanvakti.imsakiyem.com` / `ezanvakti.emushaf.net` ve isteğe bağlı sürüm kontrolü için `api.github.com` adreslerine bağlanır.
- **Minimum İzin Seti (Temel Alarm & Bildirim İzinleri):**
  - `INTERNET` — Yalnızca il/ilçe seçildiğinde Diyanet yıllık verisini indirmek ve sürüm denetimi için.
  - `POST_NOTIFICATIONS` — Namaz vakti ve ön uyarı bildirimlerini göstermek için.
  - `SCHEDULE_EXACT_ALARM` & `USE_EXACT_ALARM` — Bildirimlerin derin uykuda dahi tam namaz dakikasında tetiklenmesi için.
  - `RECEIVE_BOOT_COMPLETED` — Cihaz yeniden başlatıldığında bir sonraki vakit alarmını yeniden kurmak için.
  - `WAKE_LOCK` — Yalnızca vakit alarmı tetiklendiğinde bildirimi oluşturup bir sonraki alarmı kurana kadar (~50 ms, azami 5 sn) işlemciyi kısa süreli uyanık tutmak için.
  - `VIBRATE` — Bildirim ve kıble hizalanma titreşimi için.
  - `ACCESS_COARSE_LOCATION` & `ACCESS_FINE_LOCATION` *(İsteğe Bağlı, Yalnızca Ön Plan)* — Yalnızca kullanıcı Kıble sekmesinde "Konumum (GPS)" modunu seçerse tek seferlik kıble açısı hesaplamak için kullanılır. Arka plan konum izni (`ACCESS_BACKGROUND_LOCATION`) kesinlikle kullanılmaz.
  - *(Kişiler, Depolama, Paket Yükleme, Erişilebilirlik veya Arka Plan Servisi izni kullanılmaz.)*
- **Veri & Yedekleme Koruması:** `allowBackup="false"` ve `dataExtractionRules` ile uygulama verilerinin dışarıya yedeklenmesi kapalıdır.
- **IPC & Intent Doğrulaması:** Tüm `BroadcastReceiver` bileşenleri yalnızca izin verilen sistem/uygulama eylemlerini işler; dış URL yönlendirmeleri yalnızca `https://github.com/.../releases` adresleriyle sınırlıdır.
- **Kod Sıkıştırma (R8):** Release APK derlemeleri `isMinifyEnabled = true`, `isShrinkResources = true` ve `isDebuggable = false` ile üretilir.

## Resmi Release İmza Sertifikası (APK Doğrulama)

GitHub Releases üzerinden yayımlanan resmi Vakit Android APK paketleri aşağıdaki Release sertifikasıyla (v1/v2/v3) imzalanmaktadır:

- **Subject DN:** `CN=Vakit, OU=Mobile, O=Vakit, L=Istanbul, C=TR`
- **SHA-256 Parmak İzi:**
  ```text
  c72074c446eed3c520e6dd3e8403108027514eae18e473a52268273a842638bf
  ```

İndirdiğiniz APK'yı `apksigner` veya her Release'e eklenen `.sha256` dosyası ile doğrulayabilirsiniz:

```bash
sha256sum -c Vakit-v1.2.2.apk.sha256
```

## Güvenlik Açığı Bildirimi

Bir güvenlik sorunu tespit ederseniz lütfen doğrudan GitHub deposundaki **Issues** veya **Security Advisories** bölümü üzerinden bildirin.
