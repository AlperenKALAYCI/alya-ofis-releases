# ALYA Ofis

[Türkçe](#türkçe) · [English](#english) · [Güncel sürüm / Latest release](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/latest)

## Türkçe

**ALYA Ofis**, yerel dil modelleriyle çalışan, Windows x64 için bir masaüstü ajan çalışma alanıdır. Bir iş özeti yazabilir, uygun uzmana atayabilir, yanıtı inceleyebilir ve onayladığın teslimi yerel dosya olarak saklayabilirsin. Uygulamada 50 ajan profili ve altı örnek çalışma paketi bulunur. Ajanlar ayrı ayrı 50 model kurmanı gerektirmez; bir profilin rolü ve çalışma bağlamı ile yanıt üreten model ayrı seçimlerdir. Bu depo uygulamanın dağıtım ve güncelleme kanalıdır; kaynak kod deposu değildir.

### 1. İndirme ve sistem gereksinimleri

- **[ALYA Ofis 5.6.2 Windows x64 kurulum EXE’sini indir](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/download/v5.6.2/ALYA_Ofis_5.6.2_Windows_x64_Kurulum.exe)** (yaklaşık 77 MiB).
- Daha yeni sürümler için [Güncel sürüm](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/latest) sayfasına bak. **Assets** bölümü boş görünürse [5.6.2 dosya listesi](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/expanded_assets/v5.6.2) veya yukarıdaki doğrudan bağlantıyı kullan. **Source code (zip)** kurulum paketi değildir; **ALYA-guncelleme.json** ise uygulamanın okuduğu kayıttır.
- Kurulum paketi uygulamayı, ajan tanımlarını, örnekleri ve .NET 10 masaüstü çalışma zamanını içerir. İsteğe bağlı modeller, motor indirmeleri ve çevrimiçi güncellemeler internet ister. Uyumlu model ve motor hazırsa temel ajan üretimi yerelde yapılabilir.
- Küçük GGUF modelleriyle CPU’da başlamak mümkündür. Büyük model veya uzun bağlam daha çok RAM, GPU kullanılıyorsa daha çok VRAM ister. GPU hızlandırma, uyumlu ekran kartı ve motor gerektirir; bir modelin bulunması GPU’da çalıştığı anlamına gelmez.
- 5.6.2 kurulum EXE’sinde Windows Authenticode imzası yoktur; Windows yayıncı uyarısı gösterebilir. Dosyayı yalnızca yukarıdaki GitHub kanalından edin. EXE’nin SHA-256 değerini kontrol etmek istersen dosyanın bulunduğu klasörde PowerShell’de aşağıdaki komutu çalıştır; sonucu [5.6.2 sürümündeki](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/tag/v5.6.2) EXE özet değeriyle karşılaştır.

~~~powershell
Get-FileHash .\ALYA_Ofis_5.6.2_Windows_x64_Kurulum.exe -Algorithm SHA256
~~~

### 2. Kurulum ve model seçimi

1. Kurulum EXE’sini aç. **Konum ve kısayollar** ekranında hedef klasörü seç. Var olan ofisi yükseltiyorsan önce ALYA’yı kapat, ardından önceki **ana kurulum klasörünü** seç; yeni bir hedef seçmek eski işleri kendiliğinden taşımaz.
2. **Model merkezi** ekranında mevcut model klasörlerini ekle. **Yerinde kullanma** ikinci bir kopya oluşturmaz. **Depoya kopyalama** seçeneğini, modelleri ayrı bir klasörde toplamak istediğinde ve yeterli alanın olduğunda kullan.
3. İlk deneme için isteğe bağlı **Qwen2.5 1.5B Instruct Q4_K_M** (genel işler) veya **Qwen2.5 Coder 1.5B Instruct Q4_K_M** (kod işleri) seçilebilir. Her biri yaklaşık 1,12 GB. İkisini birden seçmek zorunlu değil. Uyumlu CPU motoru eksikse sihirbazdaki llama.cpp seçeneğini kullanabilirsin. CUDA kullanımı mevcut uyumlu LM Studio motoruna ve donanıma bağlıdır.
4. Kurulum özetini kontrol edip tamamla. Başlat menüsünden **ALYA Ofis**’i veya kurulum içindeki `Uygulama/ALYA.Ofis.exe` dosyasını aç. Uygulamanın **Modeller** ekranında bulunan GGUF modellerini ve ajan için seçilen modeli kontrol et. Görsel üretim ağırlıklarının görülmesi, onların bir sohbet modeli olduğu anlamına gelmez.

### 3. İlk görev ve teslim

1. Ofis görünümünden bir ajan veya **Merkez** üzerinden bir proje seç. Özete **amaç, girdiler, sınırlar ve çıktı biçimini** yaz. Örnek: “Ekli metne dayanarak üç maddelik çekim planı hazırla. Eksik bilgileri varsayma, ayrı listele.”
2. Hemen başlamak için **Görevi çalıştır**, daha sonra ele almak için **Sıraya kaydet**. Son görevi tekrar açabilir, çalışan işi durdurabilir veya **Devret** ile başka bir uzmana yönlendirebilirsin.
3. Yanıtı **Görev geçmişi** ve inceleme ekranında denetle. Hatalı ya da eksik yanıtı düzeltme isteğiyle geri gönder. Uzun bir metni teslim almadan önce son bölümün gerçekten tamamlandığını, varsa kaynak ve hesapların doğruluğunu kontrol et. Ajan çıktısı taslaktır; onay işlemi dışarıya yayın yapmaz.
4. Dosya gerekirse **Teslim merkezi** üzerinden uygun çıktı türünü seç. Yeni sürüm oluşturabilir, dosyanın yerel klasörünü açabilir ve bütünlüğünü doğrulayabilirsin. İncelemedeki çıktılar taslak olarak kaydedilir. Üretilen kodu kullanmadan önce ayrı bir test ortamında incele.

### 4. Çalışma alanları ve örnekler

Kurulu **Paketler** bölümündeki **Dene.txt** dosyaları adım adım örnekler içerir. Örneklerle başlamak gerçek müşteri veya proje verilerini riske atmadan akışı öğrenmeni sağlar.

| Paket | Nasıl kullanılır? |
| --- | --- |
| **51 · Araştırma** | Merkez’de iş emri hazırla, araştırmacıyı seç, dışarıda aranabilecek konuyu onayla. Teslimde kaynak bağlantısını, türünü ve erişim kaydını incele. | 
| **52 · Kuyruk** | Birden çok işi önceliklendir; tarih ve durumları takip et. Bir girdi veya bağımlılık eksikse gerekçeyi düzeltip yeniden sırala. |
| **53 · Teslim** | Uzman çıktısını öz kontrol ve müdür kontrolüyle incele; taslağı kaydet ve sonraki düzeltmeyi ayrı sürüm olarak sakla. |
| **54 · Mühendislik** | PDF paftayı aç, iki noktayla ölçeği kalibre et, sembolleri işaretle ve kablo güzergâhını kırık çizgiyle ölç. Birim fiyatları kendin girerek teklif iş emri hazırla. Örnek paftada 10 m referansla hedef 7 m güzergâh ve 2 adet L1’dir. Örnek gömülü yazılım testi bir masaüstü testidir, donanıma yükleme yapmaz. |
| **55 · Kanallar** | Kanal verisini CSV’den, kayıtlı yorumları JSONL’den içe aktar. CSV’yi UTF-8, sayaçları tam sayı olarak hazırla. Taslak ve yerel yayın takvimi, platformda otomatik paylaşım değildir. Canlı kanal bağlantısı ayrı araç ve erişim ister. |
| **56 · Hafıza ve Ses** | Uygun bir düzeltmeyi onaylayarak ajan hafızasına ekle ve sonraki işte uygulandığını denetle. Ses ayarları, mikrofon ve yanıtı okuma için uyumlu ses araçlarını yapılandır; ses ve canlı bağlantı bileşenleri temel kurulumla aynı şey değildir. |

**İsteğe bağlı entegrasyonlar:** ComfyUI işleri ayrı ComfyUI kurulumu, uyumlu modeller ve iş akışları gerektirir. TikTok LIVE örneği TikTokLive kurulu uygun bir Python ortamına ve erişilebilir canlı yayına bağlıdır. Gelişmiş ses özellikleri için paket içi yönergeleri izle. Entegrasyonların kullanılabilirliği harici araçlara, sürümlere ve hesap koşullarına bağlıdır. Teklif, ölçüm, kaynak özeti veya üretilen materyali kullanmadan önce insan denetimi yap.

### 5. Çevrimiçi güncelleme, yedek ve kaldırma

- **5.6.1 ve öncesinden geçiş:** 5.6.2’yi bir kez elle kur. Ardından **Güncellemeler** ekranına `AlperenKALAYCI/alya-ofis-releases` yaz ve kaydet. **Şimdi kontrol et** ile bağlantıyı doğrula. Kurulu sürüm kanal ile aynıysa **Güncelsin** mesajı beklenir.
- **Sonraki sürümler:** Kanal kaydedildikten sonra ALYA açılışta yeni kararlı sürümü kontrol eder. Sürüm notlarını oku, etkin iş ve çalışma panellerini kapat, **Güncellemeyi indir ve kur** seçeneğini onayla. Uygulama imzalı sürüm kaydını ve EXE’nin SHA-256 değerini doğrular, mevcut ofis verilerini yedekler ve aynı klasöre günceller. Bu işlem otomatik, onaysız kurulum değildir.
- **Yerel veriler:** Ofis bilgileri `Uygulama/ALYA_Data` altında, teslimler seçilen yerel konumda saklanır. Yedekleri ve yerel veritabanını özel tut. Bilgisayar değiştirirken uygulama kapalıyken verilerini ve kullandığın dış klasörleri ayrıca yedekle; yeni bir deneme kurulumunda yedeği doğrulamadan tek kopyanı silme.
- **Kaldırma:** Windows **Ayarlar → Uygulamalar → Yüklü uygulamalar → ALYA Ofis** üzerinden bakım aracını aç. Kaldırma, dağıtımla gelen değiştirilmemiş dosyaları hedefler; kullanıcı verileri, modeller ve yerel olarak değiştirilmiş dosyalar korunur. Yine de önemli verilerini önceden yedekle.

### 6. Sık karşılaşılan sorunlar

| Durum | İlk kontrol |
| --- | --- |
| EXE sürüm sayfasında görünmüyor | Yukarıdaki doğrudan bağlantıyı veya ayrı dosya listesini aç. |
| Model bulunmuyor | **Modeller** ekranında yeniden tara, seçilen model klasörünün erişilebilir olduğunu ve uyumlu GGUF içerdiğini kontrol et. |
| Yanıt çok yavaş, yarım ya da hatalı | Daha küçük bir model dene, bağlamı kısalt ve görevi parçalara böl. GPU bekliyorsan motoru ve boş VRAM’i denetle. |
| Model indirmesi yarıda kaldı | Aynı hedefle tekrar dene. Sunucu destekliyorsa indirme devam eder; özet eşleşmeden dosya tamamlanmış sayılmaz. |
| Güncelleme kanalı hata veriyor | Depo adını, internet bağlantısını ve [kararlı sürümde](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/latest) iki gerekli dosyanın bulunduğunu kontrol et. Doğrulamayı geçen bir paket olmadan kurulum yapma. |

Hata bildirirken [GitHub Issues](https://github.com/AlperenKALAYCI/alya-ofis-releases/issues) sayfasına uygulama ve Windows sürümü, model/motor, tekrar adımları ve kişisel bilgileri ayıklanmış hata metnini ekle. API anahtarı, veritabanı, yedek veya müşteri dosyası yükleme.

---

## English

**ALYA Ofis** is a Windows x64 desktop workspace for AI agents powered by local language models. You can write a brief, assign it to a specialist, review the response, and save approved work locally. The app ships with 50 agent profiles and six example workflow packs. You do not need 50 separate model installations: an agent’s role and working context are distinct from the model generating its responses. This repository hosts installers and the update feed, not the application source code. The steps below use the Turkish labels shown in the app.

### 1. Download and requirements

- **[Download the ALYA Ofis 5.6.2 Windows x64 installer](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/download/v5.6.2/ALYA_Ofis_5.6.2_Windows_x64_Kurulum.exe)** (about 77 MiB).
- Check [Latest release](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/latest) for newer builds. If **Assets** fails to load, open the [5.6.2 asset list](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/expanded_assets/v5.6.2) or use the direct link above. **Source code (zip)** is not the installer. **ALYA-guncelleme.json** is the update manifest consumed by the app.
- The installer includes the application, agent definitions, examples, and the .NET 10 Desktop Runtime. Optional model and engine downloads and online updates need an internet connection. Basic agent generation can run locally once a compatible model and engine are available.
- A small GGUF model is a practical starting point for CPU use. Larger models and longer context windows require more RAM and, when using GPU acceleration, more VRAM. GPU acceleration depends on compatible hardware and a compatible engine, not just the presence of model files.
- The 5.6.2 installer is not Windows Authenticode-signed, so Windows may show a publisher warning. Get the installer only from this GitHub release channel. To verify the download in PowerShell, run the command below from the download folder and compare its output with the EXE digest on the [5.6.2 release page](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/tag/v5.6.2).

~~~powershell
Get-FileHash .\ALYA_Ofis_5.6.2_Windows_x64_Kurulum.exe -Algorithm SHA256
~~~

### 2. Install and select a model

1. Run the installer and choose a destination under **Konum ve kısayollar** (Location and shortcuts). To upgrade, exit ALYA Ofis and select the existing **installation root**. Selecting a different destination does not automatically move existing jobs.
2. Under **Model merkezi** (Model Center), add your model directories. Use the existing location to avoid duplicates, or copy models to a dedicated store if you have enough disk space.
3. For a first run, optionally download **Qwen2.5 1.5B Instruct Q4_K_M** for general work or **Qwen2.5 Coder 1.5B Instruct Q4_K_M** for coding. Each is about 1.12 GB. You do not need both to start. The installer can fetch a llama.cpp CPU engine if a compatible one is missing. CUDA use depends on compatible hardware and an available LM Studio CUDA engine.
4. Review the summary and finish setup. Open **ALYA Ofis** from the Start menu or start `Uygulama/ALYA.Ofis.exe` from the installation folder. Under **Modeller** (Models), check the detected GGUF files and the model assigned to the agent. Image-generation weights are not interchangeable with language models.

### 3. Run your first task and save the deliverable

1. Pick an agent in the office view or open a project in **Merkez** (Hub). Write down the **goal, inputs, constraints, and expected output**. Example: “Use only the attached text to draft a three-item shot plan. List missing details separately rather than guessing.”
2. Choose **Görevi çalıştır** (Run task) to start now, or **Sıraya kaydet** (Save to queue) for later. You can reopen the last task, stop a running job, or delegate it with **Devret**.
3. Review the response in **Görev geçmişi** (Task history) or the review panel. Return incomplete or inaccurate work with a correction. Check that long documents actually reach their final section, and verify sources and calculations yourself. Approving a draft does not publish it externally.
4. Use **Teslim merkezi** (Delivery Center) to save a supported output locally, create a new version, open its folder, or verify its integrity. Outputs saved while under review remain drafts. Review and test generated code in a separate environment before using it.

### 4. Workflow packs and examples

Open the installed **Paketler** (Packs) area and read each pack’s **Dene.txt** walkthrough. Use the included examples before working with real projects or customer data.

| Pack | What to try |
| --- | --- |
| **51 · Research** | Prepare a work order, assign a researcher, and approve the topic that may be searched externally. Check links, source types, and access records in the report. |
| **52 · Queue** | Prioritize multiple jobs, track dates and statuses, and requeue a job after resolving a missing input or dependency. |
| **53 · Delivery** | Use self-review and manager review to inspect specialist output. Save drafts and keep revised versions separate. |
| **54 · Engineering** | Open a PDF drawing, calibrate its scale using two points, mark symbols, and measure a cable route as a polyline. Enter unit prices yourself before drafting a quote order. In the sample, the 10 m reference should produce a 7 m route and two L1 symbols. The embedded sample is a desktop test, not a hardware deployment. |
| **55 · Channels** | Import channel metrics from CSV and recorded comments from JSONL. Use UTF-8 CSV with integer counts. Drafts and the local publishing calendar do not automatically post to a platform. Live connections need separate tools and access. |
| **56 · Memory and Voice** | Approve a correction for an agent’s memory and check whether it applies the correction on its next task. Configure compatible audio tools for microphone and read-aloud features. Voice and live components are separate from basic setup. |

**Optional integrations:** ComfyUI workflows require a separate ComfyUI environment, compatible models, and workflows. The TikTok LIVE example depends on a compatible Python environment with TikTokLive and an accessible live stream. Follow the pack instructions for advanced voice setup. Availability depends on external tools, versions, and account access. Have a person review quotes, measurements, research, and generated assets before relying on them.

### 5. Online updates, backups, and uninstalling

- **Upgrading from 5.6.1 or earlier:** Install 5.6.2 manually once. Open **Güncellemeler** (Updates), enter `AlperenKALAYCI/alya-ofis-releases` and save. Click **Şimdi kontrol et** (Check now). If your installed version matches the channel version, expect **Güncelsin** (Up to date).
- **Later releases:** With a channel configured, the app checks for a newer stable version at startup. Read the notes, close active jobs and other work panels, and approve **Güncellemeyi indir ve kur** (Download and install update). ALYA verifies the signed manifest and installer SHA-256 digest, backs up existing office data, and updates the current installation. It does not install updates without confirmation.
- **Local data:** Office data is stored under `Uygulama/ALYA_Data` and deliverables are saved to the selected local path. Keep databases and backups private. Before moving to another computer, exit the app and separately back up the office data and any external project folders. Verify a backup in a separate installation before deleting the only copy.
- **Uninstall:** Open ALYA Ofis under Windows **Settings → Apps → Installed apps**. The maintenance tool targets unchanged distribution files and preserves user data, models, and locally modified files. Back up important work separately first.

### 6. Troubleshooting and support

| Problem | What to check first |
| --- | --- |
| The EXE is missing from the release page | Use the direct installer link or the expanded asset list above. |
| No models are detected | Rescan under **Modeller**, verify the folder is accessible, and check for a compatible GGUF file. |
| Generation is slow, cut off, or wrong | Try a smaller model, shorten the context, and split the task. If you expect GPU acceleration, verify the engine and available VRAM. |
| A model download was interrupted | Retry using the same destination. Downloads resume when supported by the server and are only finalized after digest verification. |
| The update channel reports an error | Check the repository name, network connection, and both required assets on the [stable release](https://github.com/AlperenKALAYCI/alya-ofis-releases/releases/latest). Do not proceed with a package that failed verification. |

For a bug report, open [GitHub Issues](https://github.com/AlperenKALAYCI/alya-ofis-releases/issues) and include the ALYA and Windows versions, model and engine, steps to reproduce, and a redacted error message. Do not upload API keys, databases, backups, or customer files.
