**Türkçe** · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: kaydırdıkça dönen 3D site

[**Paketi indir (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

[derinedaliyoruz.tech](https://derinedaliyoruz.tech) sitesini kurarken kullandığımız tasarım becerisi, örnek istekler ve kontrol listesi. Kendi konunuza uyarlayıp aynı yöntemle bir site kurabilirsiniz.

## Pakette ne var?

| Dosya | Ne işe yarar? |
| --- | --- |
| `frontend-design.zip` | Anthropic'in ücretsiz tasarım becerisi, Claude'a yüklenmeye hazır |
| `01-Ornek-Istekler.txt` | Plandan yayına kadar sırayla gönderilecek 10 istek |
| `02-Dil-Destegi.txt` | İsteğe bağlı, siteye dil seçimi ekleyen istek |
| `03-Kontrol-Listesi.txt` | Kredi harcamadan önce, her videodan sonra ve yayından önce bakılacaklar |

## Kurulum

1. İndirdiğiniz ZIP dosyasını açın. İçindeki `frontend-design.zip` dosyasını açmayın, Claude'a böyle yüklenecek.
2. Claude'da **Settings > Capabilities** bölümünden kod çalıştırma ve dosya oluşturma ayarını açın.
3. Kenar çubuğunda **Plugins** görünüyorsa **Add > Upload plugin**, **Customize** görünüyorsa **Skills > + > Create skill > Upload a skill** yolunu izleyip `frontend-design.zip` dosyasını seçin. Menüler değişirse [Claude'un yardım sayfasına](https://support.claude.com/en/articles/12512180-use-skills-in-claude) bakın.
4. [Higgsfield MCP sayfasındaki](https://higgsfield.ai/mcp) adımlarla Higgsfield'ı Claude'a bağlayın ve yeni bir sohbet açın.
5. `01-Ornek-Istekler.txt` içindeki istekleri sırayla gönderin.

Claude Code kullanıyorsanız `frontend-design.zip` içindeki klasörü `~/.claude/skills/` altına çıkarmanız yeterli. Kareleri ayırma adımı için [FFmpeg](https://ffmpeg.org/download.html) gerekir, ücretsizdir.

## Bilmeniz gerekenler

- İlk üç istek ve düzeltme turları kredi harcamaz. Görsel ve video üretimi harcar, fiyatı her seferinde Claude'a yazdırın.
- Bizim sitede yedi görsel, iki dönüş ve beş arka plan döngüsü toplam 90 kredi civarında tuttu. Fiyatlar değişebilir.
- `frontend-design` becerisi [Anthropic'in deposundan](https://github.com/anthropics/skills/tree/main/skills/frontend-design) değiştirilmeden alındı, Apache 2.0 lisanslıdır. Lisans metni ZIP'in içinde.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Tüm paketler](https://github.com/DDYapayZeka/AI-Skill-Packs)
