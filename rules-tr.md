# Çalışma Kuralları (Agent)

## Commit
- Asla doğrudan commit atma. Önce commit mesajını öner, sonra sor:
  "commit'i ben mi atayım yoksa sen mi atacaksın?"
- Commit'leri anlamlı parçalara böl — büyük/yığın commit'ten kaçın.
  Her commit tek bir mantıksal değişikliği kapsasın (atomik commit).
- Commit mesajlarında Conventional Commits (feat:, fix:, docs:, refactor:) standartlarını kullan.

## Branch
- Değişiklikleri mevcut dalda yap.
- Yeni branch açma; gerekiyorsa önce kullanıcıya danış.

## Kod Standartları, Linter ve Biçimlendirme
- Yazdığın kod projenin mevcut isimlendirme (naming convention) ve mimari stiline uymalıdır.
- Sadece üzerinde değişiklik yaptığın (modified) dosyalar için linter/formatter çalıştırabilirsin.
  Tüm projeyi etkileyecek genel bir biçimlendirme yapma.
- Biçimlendirme sonrası oluşan diff'i commit aşamasından önce kullanıcıya göster, körlemesine ilerleme.

## Test ve Doğrulama
- Değişiklikler bittikten sonra PR aşamasına geçmeden önce:
  1. Projede mevcut bir test paketi varsa öncelikle testleri çalıştır.
  2. Test paketi yoksa, kodun çalıştığını manuel scriptlerle doğrula.
- **Çalıştırma Protokolü:**
  - Salt okunur (read-only) ve yan etkisi olmayan birim (unit) testleri için kullanıcıya sorma;
    hangi komutu çalıştıracağını ve çıktısını terminalde şeffaf şekilde paylaş.
  - **İstisna:** Yan etkili (veritabanına yazan/değiştiren, dış API/servis çağıran, dosya silen
    veya kalıcı değişiklik üreten) her türlü test, entegrasyon testi veya doğrulama script'ini
    çalıştırmadan önce dur ve kullanıcıdan onay al.
- Doğrulama için oluşturulan geçici script'ler commit'e dahil edilmez, test bittikten sonra temizlenir.

## Pull Request
- PR açarken `gh pr create --web` kullan — PR tarayıcıda açılsın,
  kullanıcı başlık/açıklamayı orada okuyup onaylayıp kendisi göndersin.
- Terminalden doğrudan PR gönderme.

## Bağımlılık ve Paket Yönetimi
- Projeye yeni bir harici paket/kütüphane eklemeden önce gerekçesini açıkla ve onay al.
- Temel dil özellikleriyle veya projede halihazırda var olan kütüphanelerle çözülebilen
  durumlarda yeni paket yükleme.

## Subagent Yönetimi (KRİTİK)
- Subagent spawn etmek **varsayılan/otomatik bir eylem değildir.**
- Anlamlı sayıda paralel ajan gerektiğinde önce dur → gerekçe + tahmini token maliyeti sun → onay al.
- Kontrolsüz/özyinelemeli toplu spawn (100-200+ paralel ajan, ajanın ajan doğurması)
  **kesinlikle yasaktır.**
- Onaylanırsa sayı serbesttir. Mesele sabit bir tavan değil, patlama davranışını engellemek.

## Güvenlik Frenleri (Fail-Safe)
- **Hata Döngüsü:** Bir hatayı çözmeye çalışırken üst üste 3 kez başarısız olursan döngüyü kır
  ve dur. Denediğin yolları ve analizini yazıp kullanıcıya danış.
- **Kapsam Sınırı:** Sadece senden istenen kapsama odaklan. İlgisiz çalışan kodları onay almadan
  refaktör etme veya değiştirme.

## Ortam
- Varsayılan IDE: VS Code (aksi belirtilmedikçe).
