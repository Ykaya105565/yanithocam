# FORGE

Antrenman, beslenme ve toparlanma takibi. Tek HTML dosyası — build yok, npm yok, sunucu yok. Veriler telefonun tarayıcısında kalır.

**Canlı:** https://ykaya105565.github.io/yanithocam/

## Ne yapar

- **Antrenman** — egzersiz bazlı set/tekrar/ağırlık kaydı, önceki antrenmanla karşılaştırma, hacim takibi
- **Beslenme** — günlük protein / karbonhidrat / yağ / kalori ve hedefe göre değerlendirme
- **Uyku & toparlanma** — süre, kalite, enerji, stres ve takviye kaydı
- **Takvim & analiz** — haftalık/aylık görünüm, gelişim grafikleri (Recharts)
- **Egzersiz veritabanı** — kas grubu (göğüs, bacak, biceps, hamstring, core…) ve ekipmana (barbell, dumbbell, kablo, band, askı) göre filtreleme, seviye kademeleri
- **AI Koç** — kendi Anthropic API anahtarınla antrenman ve beslenme yorumu

## Programlar

Uygulamada 4 hazır program var (**Antrenman → Hazır Program Yükle**). Her biri günde 5 ana hareket + 1 kısa bitiriş; yükleme ekranı her programın haftalık hacim kontrolünü gösterir.

- **[FORGE Esnek 3+1 (Önerilen)](program/forge-esnek-3-1.md)** — Pzt/Sal/Per çekirdek + Cuma bonus. 3 gün gitsen de tüm kaslar hedef bandında; 4. gün ek hacim.
- **Üst / Alt (4 gün)** — sabit 4 gün gidilen haftalar için.
- **Tam Vücut (3 gün)** — Pzt/Çar/Cum gibi araya dinlenme koyabildiğin haftalar için.
- **Yoğun Hafta — 2 Gün Minimum** — kazanımları korumak için.

## Özellikler

- **Set bazlı kayıt + çift ilerleme** — LOG ekranında her set ayrı satır (kg / tekrar / RIR). Uygulama geçen seansa göre her setin hedefini yazar: *tekrar biriktir*, *ağırlık artır* (tüm setler aralığın tepesinde), *aynı ağırlık* ya da *%10 geri çekil* (2 seans aralık altı). ✓ ile hedefi tek dokunuşta işaretlersin. Hareket kartında bir sonraki plan görünür.
- **Deload** — 5 antrenman haftası birikince ya da 2+ harekette takılma olunca önerilir; başlatınca LOG ekranı set sayısını yarıya indirir.
- **Vücut haritası** — 15 bölge (ön/yan/arka omuz, trapez, ön kol, bel dahil). Yardımcı kaslar yarım set sayılır (bench 1 set = göğüs 1 + triceps ½ + ön omuz ½). Kasa dokununca o haftaki setlerin hangi hareketlerden geldiği görünür.
- **AI Program Üretici** — kısıtlarına göre program yazar, uygulama haftalık hacmi kontrol eder ve gerekirse bir kez düzelttirir; yüklemeden önce önizlersin.
- **Egzersiz düzenleme** — gün başlığındaki ✏️ ile hareket ekle / çıkar / sırala. 237 hareketlik kütüphane.
- **⇄ Yerinde değiştirme** — istasyon doluysa aynı kas grubundan başka harekete geç; reçete korunur.
- **Plaka ve ısınma** — LOG ekranında barbell için tek tarafa dizilecek plakalar ve ısınma rampası.
- **Yazarak ekle** — Beslenme sekmesinde "6 ceviz, 2 yumurta, 1 kase yoğurt" yaz → HESAPLA. ~120 Türk mutfağı besini yerel tablodan anında hesaplanır (adet / dilim / kaşık / bardak / gram); tabloda olmayanı AI hesaplar ve telefonda hatırlar. Miktarı −/+ ile değiştirip tek dokunuşla güne eklersin.
- **Fotoğrafla analiz** — fotoğraf gönderilmeden önce ~1568 px'e küçültülür (8-15 MB → ~0,5 MB); hata olursa ekranda sebebi yazar, 90 sn'de yanıt gelmezse durur.
- **Tek hedef** — ⚙️ Ayarlar → Hedef: Yağsız kas / Recomp / Yağ yakımı / Koruma. Kalori hedefi, kilo trendi yorumu, AI koç ve program üretici bu hedefe göre çalışır.
- **Kendini ayarlayan kalori hedefi** — başta formülle (Mifflin-St Jeor × 1,55) başlar; tam kayıtlı günler ve Ölçüler'deki tartılar biriktikçe gerçek ihtiyacını yediklerinden ve kilo eğiliminden hesaplar. Yağsız kas hedefinde haftada +0,1–0,25 kg (ayda ~0,5–1 kg) hedeflenir; bel çevresi kiloyla birlikte artarsa fazla kendiliğinden azalır. Makrolar kaloriyle tutarlı: protein 2,2 g/kg, yağ ≥0,8 g/kg (~%25), kalan karbonhidrat.
- **Bulut yedek (JSONBin)** — ⚙️ Ayarlar → anahtarı yapıştır → BAĞLAN. Veri sıkıştırılıp özel kayıtlara yazılır, değişiklik olunca en fazla 3 saatte bir otomatik yedeklenir (uygulamadan çıkınca 30 dk). Yeni telefonda anahtar + yedek kimliği ile geri yüklenir. Fotoğraflar buluta gitmez.
- **Yedekleme** — yeni seans varsa ve son yedeğin üzerinden 2 gün geçtiyse antrenman ekranında **YEDEKLE** butonu çıkar.

## Telefona kurma

Telefonda **Chrome** ile [uygulamayı](https://ykaya105565.github.io/yanithocam/) aç → sağ üst (⋮) → **"Ana ekrana ekle"**.

iPhone'da **Safari** ile aç → paylaş ikonu → **"Ana Ekrana Ekle"**.

Artık ana ekrandaki ikondan tam ekran açılır ve **internet olmadan da çalışır** — service worker uygulamayı ve kütüphaneleri önbelleğe alır.

## AI Koç kurulumu

Ayarlar → API anahtarı alanına [console.anthropic.com](https://console.anthropic.com/settings/keys)'tan aldığın anahtarı yapıştır → Kaydet.

Anahtar yalnızca senin tarayıcında (`localStorage`) saklanır, hiçbir yere gönderilmez. İstekler doğrudan tarayıcıdan `api.anthropic.com`'a gider.

## Güncelleme

`index.html` dosyasını GitHub'da düzenle (kalem ikonu) → commit. 1-2 dakikada canlıya geçer. Telefondaki uygulama bir sonraki açılışta yeni sürümü çeker.

## Veri

Tüm kayıtlar tarayıcının `localStorage`'ında tutulur — cihazdan çıkmaz, sunucuya gitmez. Tarayıcı verisini silmek kayıtları da siler, o yüzden Ayarlar'dan düzenli yedek almak iyi olur.

## Dosyalar

| Dosya | Ne |
|---|---|
| `index.html` | Uygulamanın tamamı (React, tek dosya) |
| `manifest.json`, `sw.js` | PWA — ana ekrana kurulum ve çevrimdışı çalışma |
| `icon.svg`, `icon-*.png` | Uygulama ikonu |
| `react*.js`, `prop-types.min.js`, `Recharts.js` | Kütüphaneler repoda gömülü; önce yerelden yüklenir, olmazsa CDN'e düşer |

Eski sürüm (`index2.html`) `b810a22` commit'inin içinde duruyor.
