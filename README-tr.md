# AI Agent Guardrails & Ruleset

[🇬🇧 English](README.md) · **🇹🇷 Türkçe** · [🇩🇪 Deutsch](README-de.md) · [🇷🇺 Русский](README-ru.md)

> Yapay zekâ kodlama ajanlarının (Claude Code, Cursor, Roo Code, Cline, Windsurf, GitHub Copilot ve benzerleri) herhangi bir projede **güvenli, düzenli ve yıkıcı olmayan** şekilde çalışmasını sağlayan; taşınabilir, dilden ve araçtan bağımsız bir kural seti.

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![AI Agents](https://img.shields.io/badge/AI-Agents-8A2BE2.svg)
![rules: TR | EN](https://img.shields.io/badge/rules-TR%20%7C%20EN-success.svg)

Bu kuralları bir repoya bıraktığında ajanın bir dizi **koruma frenine** (guardrail) kavuşur: token bütçeni patlatmaz, git geçmişini yeniden yazmaz, yıkıcı testler çalıştırmaz ve senin dokunmasını istemediğin kodu refaktör etmez. Kural seti düz markdown'dır — çalışma zamanı (runtime) yok, bağımlılık yok — bu yüzden bir proje kural/hafıza dosyası okuyan her ajanla çalışır.

---

## Neden koruma frenleri (guardrails)?

Yapay zekâ kodlama ajanları hızlı ve güçlüdür; tam da bu yüzden sınırlara ihtiyaç duyarlar. Açık kurallar olmadan bir ajan; maliyetli, geri alınamaz veya kapsam dışı işleri seve seve yapar. Bu kurallar somut başarısızlıkları önlemek için vardır:

- **Bütçe / token kontrolü** — Kontrolsüz ajan döngüleri ve toplu subagent spawn'ı parayı hızla tüketir; kurallar başıboş işi sınırlar ve dallanmadan (fan-out) önce insan onayı ister.
- **Git geçmişinin korunması** — Sürpriz doğrudan commit yok, force push yok, dalları yeniden yazma yok; değişiklikler insanın onayladığı atomik ve gözden geçirilebilir commit'ler olarak iner.
- **Yıkıcı işlemlerin engellenmesi** — Yan etkili testler, veritabanı yazmaları, dış API çağrıları ve dosya silme işlemleri sessizce değil, yalnızca açık insan onayıyla yapılmalıdır.
- **Kapsam kaymasının (scope creep) önlenmesi** — Ajan yalnızca kendisinden isteneni değiştirir; "hazır oradayken" türünden, ilgisiz kodu refaktör etme girişimleri masada yoktur.

Bir ajanın sessizce `git push --force` çektiğini, bir dosyayı sildiğini ya da tek satırlık bir düzeltmeyi 40 dosyalık bir diff'e dönüştürdüğünü hiç gördüysen, bu repo onun panzehiridir.

---

## Felsefe

Her kuralın arkasında birkaç ilke yatar:

- **İnsan-döngüde (human-in-the-loop)** — Geri alınamaz veya yan etkili eylemler önce durup insana sorar.
- **En az ayrıcalık (least privilege)** — Ajan, görev için gereken asgariyi yapar; fazlasını değil.
- **Atomik ve gözden geçirilebilir değişiklikler** — İnsanın gerçekten okuyup onaylayabileceği küçük, kendi içinde bütün commit'ler.
- **Şeffaflık** — Komutu *ve* çıktısını göster; gizli adım yok.
- **Varsayılan güvenli (fail-safe)** — Emin değilken tahmin etmek yerine dur ve sor.

---

## Repo yapısı

```text
agent-ruleset/
├── README.md       # İngilizce vitrin / entegrasyon rehberi
├── README-tr.md    # Türkçe vitrin / entegrasyon rehberi (bu dosya)
├── README-de.md    # Almanca vitrin / entegrasyon rehberi
├── README-ru.md    # Rusça vitrin / entegrasyon rehberi
├── LICENSE         # MIT lisansı
├── rules-en.md     # Kanonik kural seti — İngilizce
├── rules-tr.md     # Kanonik kural seti — Türkçe
├── rules-de.md     # Kanonik kural seti — Almanca
└── rules-ru.md     # Kanonik kural seti — Rusça
```

**Her `rules-*.md` kanonik ve eşdeğer bir kural setidir** — `rules-en.md` (İngilizce), `rules-tr.md` (Türkçe), `rules-de.md` (Almanca) ve `rules-ru.md` (Rusça) anlamca birbirinin aynısıdır. **Ekibinin diline uyanı seç** ve diğerlerini görmezden gel; projene yalnızca birini bağlarsın.

---

## Entegrasyon rehberi

Bir teslim yöntemi seç (submodule, kopyalama veya symlink), ardından kullandığın aracı kural dosyasına yönlendir. Temel fikir şu: **aynı kural seti içeriği, her aracın beklediği dosya adına yalnızca yeniden adlandırılır, symlink'lenir veya import edilir.**

> **Not:** Aşağıdaki her komutta `<your-username>` yerine kendi GitHub kullanıcı/organizasyon adını yaz.

### a) Git submodule (senkron kalmak için önerilir)

Kural setini bir submodule olarak ekle; böylece tek bir doğruluk kaynağına (single source of truth) sahip olur ve üst depodan (upstream) güncellemeleri çekebilirsin.

```bash
git submodule add https://github.com/<your-username>/agent-ruleset.git .agent-ruleset
```

Klonladıktan sonra ekip arkadaşların şununla başlatır:

```bash
git submodule update --init --recursive
```

Sonradan en güncel kuralları çekmek için:

```bash
git submodule update --remote --merge
```

**Artı:** tek doğruluk kaynağı — bir kez güncelle, her yerde çek. **Eksi:** submodule biraz sürtünme ekler (ekstra başlatma adımı, güncel tutulması gereken ek bir işaretçi).

### b) Kopyalama veya symlink (en basit, submodule mekanizması olmadan)

Dosyayı doğrudan projene **kopyala**:

```bash
# yerel bir klondan
cp rules-en.md ../my-project/AGENT_RULES.md

# ya da doğrudan indir
curl -fsSL https://raw.githubusercontent.com/<your-username>/agent-ruleset/main/rules-en.md -o ../my-project/AGENT_RULES.md
```

Kaynak değiştikçe canlı/güncel kalması için bunun yerine **symlink** kullan (kaynak yerelde olduğunda işe yarar):

```bash
# Bir symlink hedefi, bağlantının kendi konumuna göre çözümlenir; bu yüzden
# göreli hedef yalnızca dizin düzeni uyuyorsa çalışır. Mutlak hedefi tercih et.
ln -s "$PWD/rules-en.md" ../my-project/AGENT_RULES.md
```

### c) Popüler araçlara bağlama

Her ajan kurallarını belirli bir dosya veya dizinde arar. Kural setini doğru ada eşle:

| Araç | Beklenen kural dosyası / konumu | Ruleset'i nasıl bağlarsın |
| --- | --- | --- |
| **Claude Code** | `CLAUDE.md` (proje hafızası, otomatik yüklenir; kişisel/commit'lenmeyen notlar için `CLAUDE.local.md`) | Kural setini `CLAUDE.md` içine kopyala/symlink'le ya da `CLAUDE.md` içine ona atıf veren bir `@path` import satırı ekle. |
| **Cursor** | `.cursorrules` (eski tekil dosya) **veya** `.cursor/rules/*.mdc` (yeni kural dizini) | `.cursorrules` içine kopyala/symlink'le ya da `.cursor/rules/` altında bir `.mdc` kural dosyası ekle. |
| **Roo Code** | `.roo/rules/` dizini **veya** `.roorules` dosyası | Kural setini `.roo/rules/` içine bırak ya da `.roorules` olarak kopyala/symlink'le. |
| **Cline** | `.clinerules` dosyası (**veya** `.clinerules/` dizini) | `.clinerules` içine kopyala/symlink'le ya da `.clinerules/` içine bir dosya olarak ekle. |
| **Windsurf** | `.windsurfrules` | Kural setini `.windsurfrules` olarak kopyala/symlink'le. |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Kural setini `.github/copilot-instructions.md` olarak kopyala/symlink'le. |

Tablodan sonra örüntü her zaman aynıdır — kopyalayarak yeniden adlandır ya da symlink ile canlı tut:

```bash
# Kopyala: kuralların anlık görüntüsünü aracın beklediği adla al
cp rules-en.md ../my-project/.cursorrules

# Symlink: yerel bir kaynaktan otomatik güncel tut (güvenilirlik için mutlak hedef)
ln -s "$PWD/rules-en.md" ../my-project/CLAUDE.md
```

---

## Hızlı başlangıç

1. **Dilini seç** — `rules-en.md` (İngilizce), `rules-tr.md` (Türkçe), `rules-de.md` (Almanca) veya `rules-ru.md` (Rusça).
2. **Projene bırak** — yukarıdaki yöntemlerden biriyle (submodule, kopyalama veya symlink).
3. **Aracının konvansiyonuna göre yeniden adlandır** — ör. `CLAUDE.md`, `.cursorrules`, `.windsurfrules`, `.github/copilot-instructions.md`.
4. **Commit'le** — böylece tüm ekibin ajanları aynı koruma frenlerini paylaşır (`<your-rules-file>` yerine 3. adımda seçtiğin adı yaz):

```bash
git add <your-rules-file> && git commit -m "Add AI agent guardrails"
```

---

## Katkı

Kuralları iyileştiren, netleştiren veya genişleten PR'lar memnuniyetle karşılanır. **Tek koşul:** tüm dil sürümlerini senkron tut — her `rules-*.md` anlamca diğerleriyle eşleşmeli, aynı şekilde her `README*.md`. Birindeki değişiklik diğerlerinin hepsinde de eşdeğer şekilde yapılmalı.

## Lisans

[MIT Lisansı](LICENSE) altında yayımlanmıştır.
