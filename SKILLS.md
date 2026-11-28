# Önerilen skill'ler

Bu liste başkalarının yazdığı skill'lere bağlantı verir. Dosyaları bu repo'ya kopyalanmamıştır. Her skill kendi lisansıyla kendi kaynağından kurulur.

Kurmak için Node.js gerekir. Komutlar `npx skills` aracını kullanır. Kurmadan önce kaynak repo'daki `SKILL.md` dosyasını oku: skill'ler Claude'a talimat verir ve bazıları bilgisayarında komut çalıştırır.

| # | Skill | Ne yapar | Kaynak | Lisans |
|---|---|---|---|---|
| 1 | grill-me (+ grilling) | Claude sana soru sorarak ne yapılacağı konusunda anlaşana kadar seni sıkıştırır. `grill-me` işi `grilling` skill'ine devreder, ikisini birlikte kur | [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me), [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) (mattpocock/skills) | MIT |
| 2 | agent-browser | Ajanın tarayıcıyı komut satırından sürmesi | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser/tree/main/skills/agent-browser) | Apache-2.0 |
| 3 | find-skills | İş için uygun skill arar ve kurmayı önerir | [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) | MIT |
| 4 | frontend-design (Anti-UI Slop yerine) | "Yapay zeka işi" görünen arayüz yerine özgün tasarım üretir | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Skill klasöründeki `LICENSE.txt` |
| 5 | web-design-guidelines | Arayüz kodunu Vercel'in Web Interface Guidelines kurallarına göre denetler | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | Repo'da lisans dosyası yok |
| 6 | canvas-design | Tasarım felsefesi yazıp PNG ya da PDF poster çizer | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | Apache-2.0 |
| 7 | seo-audit | Teknik ve sayfa içi SEO denetimi | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit) | MIT |
| 8 | ai-seo | Yapay zeka aramalarında alıntılanma denetimi | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ai-seo) | MIT |
| 9 | video-lens | YouTube videosundan transkriptle özet ve HTML rapor | [kar2phi/video-lens](https://github.com/kar2phi/video-lens/tree/main/skills/video-lens) | MIT |
| 10 | video-use | Videoyu konuşarak düzenleme (`ffmpeg` gerekir) | [browser-use/video-use](https://github.com/browser-use/video-use) | MIT |
| 11 | content-strategy | Konu planı, içerik takvimi, editoryal çerçeve | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/content-strategy) | MIT |
| 12 | pricing | Fiyat sayfası yapısı, plan isimlendirme, dönüşüm | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/pricing) | MIT |

Lisans sütunu kaynak repo'nun lisans dosyasından okunmuştur. Skill'i kopyalamadan ya da dağıtmadan önce kaynağındaki güncel lisansı kontrol et.

## Kurulum komutları

Kurulum komutları denenmemiştir. Çalışmazsa kaynak repo'nun README'sine bak.

```powershell
npx skills add mattpocock/skills --skill grill-me --agent claude-code
npx skills add mattpocock/skills --skill grilling --agent claude-code
npx skills add vercel-labs/agent-browser --skill agent-browser --agent claude-code
npx skills add vercel-labs/skills --skill find-skills --agent claude-code
npx skills add anthropics/skills --skill frontend-design --agent claude-code
npx skills add vercel-labs/agent-skills --skill web-design-guidelines --agent claude-code
npx skills add anthropics/skills --skill canvas-design --agent claude-code
npx skills add coreyhaines31/marketingskills --skill seo-audit --agent claude-code
npx skills add coreyhaines31/marketingskills --skill ai-seo --agent claude-code
npx skills add kar2phi/video-lens --skill video-lens --agent claude-code
npx skills add browser-use/video-use --skill video-use --agent claude-code
npx skills add coreyhaines31/marketingskills --skill content-strategy --agent claude-code
npx skills add coreyhaines31/marketingskills --skill pricing --agent claude-code
```

Notlar:
- `grill-me` tek başına çalışmaz, `grilling` skill'i de kurulu olmalı.
- `video-lens` kendi Python ortamını kurar ve rapordan paylaşım linki üretebilir. Link üretmeden önce ne yayınlanacağına dikkat et.
- `seo-audit`, `ai-seo`, `content-strategy` ve `pricing` başka skill'lere de yönlendirir (`programmatic-seo`, `schema`, `copywriting`, `paywalls`). Bunlar bu listede yok, aynı repo'dan ayrıca kurulabilir.
- `agent-browser` ayrıca `npm install -g agent-browser` ve Chromium indirmesi ister.
- `video-use` için `ffmpeg` kurulu olmalı.
- `web-design-guidelines` kuralları çalışırken internetten çeker.
