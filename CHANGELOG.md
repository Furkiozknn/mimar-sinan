# Değişiklik günlüğü

## v1.4 · Aralık 2026 (karşılaştırma turu)

Yalnızca gösterim eklentileri: simülasyon, puanlama, yıldız eşikleri ve mevcut kayıt anahtarları değişmedi.

- **Kademe şeridi:** sonuç ekranında «Yerçekimi · Deprem · Güvenlik payı» her biri ✓ / ✗ / – (ulaşılmadı). Mevcut değerlendirme çıktısından okunur, yeni hesap yok.
- **Gerilme rekoru ve taş farkı:** tamamlanan siparişte en çok gerilme kişisel en iyiyle karşılaştırılır, artan taş 3. yıldız sınırıyla birlikte gösterilir. Yeni anahtar: `mimarsinan.bestmargin`. Günlük ve `?auto`/`?nosave` yazmaz.
- **Çöküş sonrası «şunu dene» ipucu:** ilk kırılan parçanın nedenine göre tek cümlelik kural tabanlı öneri (payanda, ek ayak, altına dayanak…). Yalnızca testten sonra görünür; Tahmin Et'i etkilemez. Türkçe ve İngilizce.

## v1.3 · Aralık 2026 (oynanış turu)

Yalnızca eklentiler: simülasyon, puanlama, bulmaca ve mevcut kayıt anahtarları değişmedi.

- **İlk sipariş yönlendirmesi:** yeni oyuncu Mescit'i ilk kez açtığında (kayıtlı yerleşim yokken) ekranın üstünde 3 adımlı bir ipucu satırı çıkar: parça seç ve koy → şartları tamamla → iskeleyi kaldırıp sına. Yalnızca oturumluktur, kayıt anahtarı yoktur; ilk test başlayınca, yerleşim kaydedilince ya da Günlük/`?auto`/`?nosave` modlarında görünmez. Türkçe ve İngilizce.
- **Çöküş geri bildirimi:** yapı çökerken kısa bir titreşim (Ayarlar'daki Titreşim açıksa; «Hareketi azalt» açıkken yok) ve taş yere inerken iki alçak gümleme sesi (Web Audio) eklendi. Tanı paneli zaten çöküş anında açılıyordu, o aynen kaldı.
- **En az taş rekoru:** tamamlanan her siparişte kullanılan taş birimi, o sipariş için kişisel rekorla karşılaştırılıp sonuç ekranında gösterilir (ilk rekor / yeni rekor / mevcut rekor). Yeni anahtar: `mimarsinan.beststone`. Günün meydan okuması ve `?auto`/`?nosave` rekor yazmaz. Yıldız hesabı değişmedi.

## v1.2 · Aralık 2026

- **Hızlı menü & dokunmatik:** uzun basmayla açılan radyal menüde hedef parçayı doğrudan silme düzeltildi; uzun basma yalnızca dokunmatik/kalem işaretçilerle sınırlandı ve yanlışlıkla açılmayı önlemek için 500 ms'ye çıkarıldı.
- **Klavye & kısayollar:** Ayarlar penceresi artık `Esc` ile kaydedip kapanır (oyun içi Duraklat→Ayarlar'da `Esc`/`P` oyunu yanlışlıkla devam ettirmez); `Ctrl`/`Alt`/`Cmd` tuşları oyun kısayollarıyla çakışmaz; Süleymaniye tepsisindeki 10. parça için `0` tuşu eklendi.
- **Mobil & erişilebilirlik:** çöküş tanı paneli ve mobil gerilme göstergesi dinamik `--hudb` konumuna alındı; yatay telefonda 10 parçalı tepsi kaydırılabilir hâle getirildi; viewport yakınlaştırma kilidi (`maximum-scale=1, user-scalable=no`) kaldırıldı; ana menü sürüm etiketinde Usta defteri görünürleştirildi; `ArenaCore` hareket azaltma ayarı `reducedMotion` ile hizalandı.
- **Görsel, ses & kararlılık:** bitiş ekranında Stil 3D gökyüzü dokusu gün batımına döner; çöküş enkaz renklerindeki kayma düzeltildi; Günlük Meydan Okuma ön bilgisinde dil değiştirirken günlük mod korunur; yükleme ekranı varsayılan dili oyun diliyle eşitlendi; WebGL bağlam kaybında otomatik kurtarma eklendi; duraklatma/arka planda ses zamanlayıcısı boşa dönmez; açılışta çift taş doku çizimi ve `buildSkyline()`/`buildScaffold()` geçici bellek tahsisatları temizlendi.
- **Paylaşım & kod senkronu:** OG/Twitter paylaşım kartı `docs/card-3d.jpg` olarak güncellendi; `sim.js` ile `index.html` simülasyon bloğu yeniden eşitlendi.

## v1.1 · Kasım 2026

- **Yenilikler penceresi:** ana menüde sürüm etiketi (v1.1 · Kasım 2026); tıklayınca bu güncellemenin maddeleri açılır (Türkçe ve İngilizce). Esc ile kapanır.
- **Usta defteri:** son 8 denemenin sonucu (sipariş, ayakta/çöktü/eksik, yıldız, kullanılan taş, en yüksek gerilme) yerelde, `arena.mimar.history` anahtarında tutulur ve Yenilikler penceresinde listelenir. Mevcut kayıt anahtarlarına (`arena.mimar.save`, `settings`, `best`) dokunulmadı; `?auto` ve `?nosave` ile yazılmaz, günün meydan okuması deneme sayılmaz.
- **Diğer oyunlar:** ana menüye `furkiozknn.github.io` oyunlar sayfasına giden «Diğer oyunlar» bağlantısı eklendi.
- **Klavye:** Esc, sipariş haritasından ana menüye ve sipariş ön bilgisinden haritaya geri götürür (daha önce yalnız duraklatma ve ayarlarda çalışıyordu).
- **Sayfa:** `<title>` ve açıklama Türkçeleştirildi (sayfa dili `tr` iken İngilizce kalmıştı); Open Graph ve Twitter paylaşım kartı (`docs/card.jpg`), `canonical`, `theme-color` ve sekme simgesi eklendi (hiçbiri yoktu); Türkçe 404 sayfası eklendi.
- **Test:** `test/duman.mjs` duman testi eklendi (sayfa açılışı, konsol hatası, harita → sipariş → parça yerleştirme, duraklatma, telefonda taşma, Yenilikler penceresi, 15 siparişi bitiren bot).

## v1.0 · Kasım 2026

İlk sürüm: 3 dönemde 15 sipariş, kendi yazdığımız taş statiği simülasyonu, çizgi-mavi arayüz yenilemesi; ayrıntı için README.
