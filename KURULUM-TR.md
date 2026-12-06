# DİL-KOÇ – Android'e kurulabilir web uygulaması (MVP v0.2)

## Android telefona yükleme
1. Bu klasörü HTTPS destekli bir web adresinde yayınla (ör. GitHub Pages).
2. Android telefonda Chrome ile yayınlanan adresi aç.
3. Chrome menüsünden **Uygulamayı yükle** veya **Ana ekrana ekle** seçeneğine dokun.

## GitHub Pages ile yayınlama
1. GitHub'da `dil-koc-app` adlı bir depo oluştur.
2. ZIP içindeki klasörün içindeki dosyaları (index.html, manifest, service-worker.js, icons klasörü) deponun köküne yükle.
3. Settings → Pages → Deploy from a branch → `main` ve `/ (root)` seçip kaydet.
4. Oluşan HTTPS adresini Chrome'da açıp yükle.

## Bu sürümde çalışanlar
- Ana sayfa, dersler, çalışma planı, analiz ve koç ekranları
- Günlük soru sayacı (+10 / -10) ve günlük hedef göstergesi
- Görevleri işaretleme ve bugünün verilerini cihazda saklama
- Tarihe göre haftalık takvim ve çevrimdışı önbellek
- 7 derslik başlangıç listesi

## Henüz tamamlanmayanlar – açıkça bilinmeli
- Koç sohbeti gerçek yapay zekâ değildir; örnek yönlendirmeler verir.
- Gerçek ders/konu anlatımları, soru bankası, deneme sınavı ve sonuç girişi henüz eklenmedi.
- Öğrenci/veli hesapları, bulut senkronizasyonu ve yönetici paneli henüz yoktur.
- Bu paket APK değildir; HTTPS üzerinden PWA olarak kurulabilir. APK için Android paketleme ve imzalama gerekir.
- Gerçek yapay zekâ bağlantısı için sunucu tarafında API anahtarı saklayan güvenli bir servis kurulmalıdır; anahtar uygulamanın HTML dosyasına konulmamalıdır.
