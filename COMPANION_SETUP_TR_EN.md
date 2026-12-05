# Formivra V1 — ağsız PC aracı / offline PC tool

**Paket 3-B doğrulama / validation:** Kayıpsız JPEG master düzeltmesiyle 35/36 (%97,22) kamera; yerel kalite kapılarından geçen 100.000 üçgenli, 3.791.744 bayt mobil GLB, 352,22 sn. ZIP ve master Android’le ortak Kotlin kodu JVM birim ortamında çalıştırılarak üretildi. Telefonda GLB görüntüleme/dışa aktarma Paket 4’te doğrulanacaktır. / The shared Android master/ZIP code was executed on the host JVM; 35/36 cameras and a 3,791,744-byte, 100k-triangle mobile GLB passed local gates in 352.22s. Physical Android viewing/export remains Package 4. Scale and absolute accuracy are unverified.

## Türkçe
Bu paket Android fotoğraf ZIP’ini kendi Windows PC’nizde COLMAP fotogrametriyle gerçek fotoğraflardan yüzey ağına çevirir. Sunucu, hesap, token, ADB veya telefon-PC ağ eşleştirmesi gerekmez. Üretim internet kullanmaz. İlk kurulum yalnız ücretsiz resmî bağımlılık indirmelerini gerektirir. Elektrik ve kendi donanımınızın maliyeti size aittir.

**Gereksinimler:** Windows 10/11 x64, Python **3.12 x64** ve Python Launcher (py), NVIDIA CUDA GPU **8 GB VRAM** (RTX 4060 üzerinde doğrulanır), güncel NVIDIA sürücüsü, **16 GB RAM** (işe başlarken en az 4 GiB kullanılabilir), **33 GiB boş disk**. 25 GiB disk payı korunur; kota altına düşülürse yalnız bu iş durdurulur. Diğer uygulamaları kapatmaz. GPU için en az 4 GiB boş VRAM gerekir. CPU-only/Mac/AMD bu sürümde desteklenmez. Büyük setlerin aynı bellek ve sürede biteceği garanti edilmez; zaman aşımı 25 dakikadır.

1. Bu paketi yazılabilir bir **NTFS** klasörüne çıkarın; ZIP içinden çalıştırmayın. Boşluk içeren yollar desteklenir. Python’u [python.org](https://www.python.org/downloads/windows/) üzerinden Python Launcher ile kurun.
2. [Resmî COLMAP 4.2.1 sürümünden](https://github.com/colmap/colmap/releases/tag/4.2.1) **Windows CUDA** paketini indirin. Lisanslarını okuyun; bin/colmap.exe ve yanındaki DLL/plugin klasörlerini birlikte çıkarın. Gerekirse Microsoft’un resmî x64 Visual C++ çalışma zamanını kurun. Bu paket üçüncü taraf GPU ikililerini dağıtmaz.
3. Terminali bu klasörde açın (COLMAP yolunu kendi indirdiğiniz klasörle değiştirin):

```bat
Formivra.cmd setup --colmap-folder "COLMAP"
Formivra.cmd check
Formivra.cmd build "photos.zip" "model.glb" --consent-local-processing
```

Kurulum yerel .venv ve .tools oluşturur; geliştiricinin disk yolu veya özel ortam değişkeni gerekmez. Sadece resmî PyPI’den sabit sürümleri indirir. Python Launcher yoksa Python 3.12 ile setup.py setup --colmap-folder "COLMAP" çalıştırılabilir. COLMAP exe SHA-256: 9418a14c93d4a5eec5eb33ebf48a917403b5faa7ab5d2232f23e50c206d9e427. Farklı ikiliyi doğrulanmış saymaz.

4. Android: fotoğraf çek/seç → kalite uyarılarını incele → **Fotoğraf ZIP’ini hazırla** → hak iznini onayla → ZIP’i dosya seçicisiyle kaydet. Örtüşen, sabit nesne içeren 12–100 farklı fotoğraf gerekir. 36 evrensel optimum değildir. ZIP’te yalnız fotoğraflar ve kaynak/lisans/atıf vardır. Fotoğraf asılları korunur.
5. ZIP’i normal kablo/dosya aktarımıyla PC’ye taşıyın. build komutunda **yeni** bir .glb adı verin. Mevcut dosyalar üzerine yazılmaz. Her seferinde tek GPU işi çalışır. Kontrol ve yüzey eşikleri geçilmeden başarı verilmez. Mobil türev yaklaşık 100 bin yüz, 2048 doku ve en fazla 8 MiB hedefler. Eşikleri geçemeyen veri hata verir; sahte model üretmez.
6. model.glb ve model.provenance.json oluşur. GLB’yi telefona aktarın → fotoğraf projesini açın → 3. GLB’yi bu projeye içe aktar → incele/döndür/yakınlaştır → GLB dışa aktar. Bağımsız bir GLB için Projeler → GLB model içe aktar kullanılabilir. PLY Gaussian görüntüleme Android’de ayrı veri türüdür; bu araç Gaussian üretmez ve PLY yerine GLB teslim eder.
7. Ctrl+C yalnız bu aracın alt süreçlerini durdurur. Kaynak ZIP korunur. Günlükler artifacts/jobs/<iş>/, başlatıcı sonuçları artifacts/launcher-<kimlik>/ altındadır. Başarısız işlemde görüntü/logları saklayarak nedenini inceleyin; rastgele kalite eşiği düşürmeyin. İş klasörleri yerel fotoğraf kopyalarını içerir; ihtiyacınız bittiğinde kendi artifacts klasörünüzden silebilirsiniz. Otomatik yükleme veya uzak saklama yoktur.

**Sınırlar:** Nesne sabit, çevresinde hareketli kamera gerekir; parlak/şeffaf/dokusuz nesneler başarısız olabilir. Kalibrasyon yok; mutlak ölçüm doğruluğu onaylanmadı. Poisson yüzeyindeki boş alanlar interpolasyondur. Mobil türev basitleştirilmiştir; tam çözünürlüklü yerel model artifacts altında korunur. Fotoğrafları paylaşma hakkınızın ve atıf yükümlülüklerinin sorumluluğu sizdedir. Bulut dosya sağlayıcısı seçerseniz onun eşitleme davranışı ayrıca geçerlidir.

## English
Runs entirely on **your own Windows PC**: Android photo ZIP → COLMAP photogrammetry → validated, photo-textured mobile GLB. No server, subscription, account, token, ADB or pairing. Setup downloads free dependencies; processing is offline.

**Requirements:** Windows 10/11 x64; Python **3.12 x64 with py launcher**; NVIDIA CUDA GPU with **8 GB VRAM**, current driver, at least 4 GiB VRAM free; **16 GB RAM**, at least 4 GiB available; **33 GiB free disk**, including a preserved 25 GiB reserve; writable **NTFS** destination. CPU-only, AMD and Mac are unsupported in this V1. The 25-minute deadline and hardware limits are admission guards, not a performance promise for every scene.

Extract this source package. Install Python from python.org. Download and extract the official **COLMAP 4.2.1 Windows CUDA** release above, retaining bin/DLL/plugins. Install official Microsoft VC++ x64 runtime if needed. Read its separate third-party terms. Run the three commands above, replacing paths with your own. setup creates only this package’s .venv/.tools; no developer paths or secret environment variables are required. With no py launcher, invoke setup.py setup using Python 3.12 directly.

On Android, capture/select 12–100 distinct overlapping images, review quality, open photo ZIP preparation, enter source/permission/attribution, consent and save. Transfer the ZIP to the PC, run build with a new output name and the explicit local-processing consent flag. One job at a time; archive size, paths, hashes, decoded images and unchanged native quality gates are checked. Output is a separately labelled approximately 100k-face/2048-texture GLB, at most 8 MiB, plus a provenance sidecar. Existing output files are never overwritten. Unsupported filesystem publication fails safely.

Transfer model.glb back to the phone, reopen the photo project → 3. Import GLB into this project → inspect/orbit/zoom → export. Projects → Import GLB can also create an independent model project. Android Gaussian PLY remains a separate viewing mode; this tool produces a mesh, not Gaussian splats. Scale is uncalibrated, absolute accuracy unverified; Poisson interpolation and mobile simplification are disclosed. Transparent, reflective or textureless objects can fail. No fabricated fallback model. Ctrl+C terminates only the tool’s children and preserves the ZIP. Local photos, original mesh, metrics and logs remain under artifacts for review; delete only your own job files when finished.

## Distribution / dağıtım
Only the source scripts, tests, instructions and license notices are distributed here. Do **not** copy a prepared .venv or .tools to another PC as an installer. Each PC installs official binaries independently. Formivra-owned source is not granted an unsolicited open-source license by this package; distribution rights remain with its owner. Third-party licenses are detailed in THIRD_PARTY_NOTICES.md and licenses/. No blanket binary redistribution clearance is claimed.

Tests: .venv\Scripts\python.exe -m unittest discover -s tests -v


## Photo master policy / Fotoğraf master ilkesi
Önizlemelerden bağımsız JPEG master saklanır. Uygun JPEG’in pikselleri ve sıkıştırma tabloları yeniden kodlanmadan korunur; orientation normalleştirilir. Gerektiğinde dönüşüm tek tek ve mevcut düşük RAM bitmap sınırlarıyla yapılır. Yalnız kamera make/model/focal/35mm eşdeğeri saklanır; GPS/serial/MakerNote/XMP çıkarılır. Eksik odak tahmin edilmez. Kayıplı eski ZIP’te silinen ayrıntı geri gelmez: orijinalleri yeniden içe almak gerekir. Eşikler aynı kalır, mapper tohumu tekrar üretilebilirlik için 0’dır.
JPEG masters are separate from UI previews. Eligible JPEG coefficients/quantization are retained without recompression; orientation is normalized. Required conversions keep existing sampled bitmap limits, one image at a time. Only whitelisted camera metadata survives; no invented focal values. Reimport originals rather than upscaling a lossy old ZIP. Quality thresholds are unchanged; mapper seed is fixed at 0.
