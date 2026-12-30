---
name: isletme-teslim
description: Türkiye'deki işletmelere satılabilir randevu, sipariş ve yönetim sistemleri için mimari, UX, WhatsApp bildirim, KVKK ve yayınlama kuralları.
---

# İşletme Teslim Standartları

## Veri ve Çakışma Kuralları
- Randevu kayıtlarında çakışmayı (double-booking) veritabanı/işlem seviyesinde engelle.
- Personel bazlı çalışma saatleri, mola aralıkları, hizmet süresi ve tatil günlerini ayrı tut.
- İptal, erteleme ve durum geçmişini (beklemede, onaylandı, tamamlandı, gelmedi) logla.

## Türkiye Yerelleştirme ve İletişim
- Tarih/saat formatını `DD.MM.YYYY HH:mm`, para birimini `₺` / `TL`, telefon doğrulamasını `05XX` formatına göre kur.
- Randevu oluşturma ve hatırlatma için WhatsApp mesaj şablonu ve/veya bağlantı üretici ekle.
- Sayfalarda Google Haritalar konumu, çalışma saatleri ve hızlı arama/iletişim butonları bulundur.

## Panel ve Müşteri Akışı
- Müşteri tarafında 3 adımda (Hizmet -> Tarih/Saat -> İletişim) randevu alınabilsin.
- İşletme panelinde günlük takvim, onay/red, müşteri notu ve basit gelir özeti olsun.
- Mobil görünümde yatay taşma ve kilitlenen modal bırakma.

## Güvenlik, Yasal ve Teslim
- KVKK aydınlatma/onay kutusu ve gizlilik sayfası iskeleti ekle.
- `.env.example` dosyasını eksiksiz oluştur; gizli anahtarları koda yazma.
- Teslim öncesi build, kritik form doğrulama ve mobil/masaüstü kontrol listesini raporla.
