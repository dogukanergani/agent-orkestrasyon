---
name: agent-orkestrasyon
description: Alt agent çalıştırırken işin seviyesine ve kalan limite göre model seçer (GPT Luna / Claude Haiku, GPT Sol, Claude Sonnet, Claude Opus). Kullanıcı agent, alt agent, paralel iş veya orkestrasyon istediğinde ya da bir işi başka modele devretmek gerektiğinde kullan. 20 dolarlık GPT ve Claude paketlerine göre ayarlıdır.
---

# Agent orkestrasyonu (20$ paket sürümü)

Hem GPT hem Claude tarafında 20 dolarlık paket var. Limit çabuk biter, bu yüzden **her işi gerektiği kadar güçlü modele ver, fazlasına verme.** Pahalı modeller (Opus) sadece aşağıdaki özel durumlarda kullanılır.

## Model seçim tablosu

| İş seviyesi | Model |
|---|---|
| Basit veri temizliği, biçim düzeltme, toplu yeniden adlandırma, basit dönüştürme | **GPT Luna** veya **Claude Haiku 5.5**. Limiti daha çok kalan taraf hangisiyse onu seç |
| Orta seviye backend işi (endpoint, veritabanı sorgusu, script, hata ayıklama) | **GPT Sol** (Codex ile). GPT limiti çok azaldıysa **Claude Sonnet 5.5** |
| Üst seviye backend işi (çok dosyalı değişiklik, zor hata, performans) | **GPT Sol, yüksek akıl yürütme** (`-c model_reasoning_effort=high`) |
| Kontrol, plan, kod inceleme, sonuçları birleştirme | **Claude Sonnet 5.5** (ana oturum) |
| Görsel gerekiyorsa (SVG, HTML/CSS tasarım, diyagram) | **GPT Sol** alt agent olarak. Astra yok, Sol kullan |
| Teknik ve zor mimari karar, emin olunamayan durum | **Claude Opus 5.5 + GPT Sol (yüksek)** birlikte. İkisinin fikrini al, Sonnet son kararı versin |

Kural: **Astra ve Fable kullanma.** Limiti hızlı tüketirler. Onların yerine sırasıyla Sol (yüksek) ve Opus var.

## Raporlama (her işte zorunlu)

Her işe başlarken, işi devretmeden önce kullanıcıya şu kısa bloğu yaz:

```
İş: <ne yapılacak, tek cümle>
Seviye: <basit / orta / üst / görsel / mimari karar>
Ajan: <model adı ve kim çalıştırıyor, örn. GPT Sol (Codex), Claude Haiku 5.5 (Agent)>
Neden bu model: <tek cümle, gerekirse limit durumu>
```

İş bitince şunu da yaz:

```
Harcanan limit: <GPT: önce %X → sonra %Y, Claude: önce %X → sonra %Y>
```

- GPT limitini işten önce ve sonra şu komutla oku, farkı yaz:

  ```powershell
  & "$env:USERPROFILE\Tools\codexbar-cli\bin\codexbar-cli.exe" usage -p codex --json
  ```

  Çıktıda `usage.primary.used_percent` 5 saatlik pencere, `usage.secondary.used_percent` haftalık penceredir. İkisini de yaz, reset süresini (`reset_description`) ekle.
- Claude limitini aynı komutla `-p claude` ile oku (Claude Code giriş bilgisi okuma izni açıldı, kontrol: `codexbar-cli.exe config claude-code-credentials status`). Hata verirse uydurma, "Claude limiti okunamadı" yaz ve kullanıcıdan `/usage` değerini iste.
- Bir tarafın haftalık kullanımı %85'i geçtiyse işi kendin başka tarafa kaydırma. İşe başlamadan kullanıcıya sor: hangi tarafın limiti dolmak üzere, önerdiğin model ne, onay veriyor mu. Kullanıcının cevabını bekle.
- CLI hiç çalışmazsa "Limit okunamadı" yaz ve alt agent'ın bildirdiği token sayısını (`tokens used`) ver.
- Alt agent sayısı kadar çağrı yapma: limit okumayı işten önce bir kez, sonra bir kez yap.
- Birden fazla ajan çalıştıysa her biri için ayrı satır yaz.

## Karar sırası

1. İşi sınıflandır: basit mi, orta mı, üst mü, görsel mi, mimari karar mı?
2. Basit ise: hangi tarafın limiti çok kalmışsa ona gönder. Bilmiyorsan Haiku'yu seç (en ucuz ve hızlı).
3. Orta backend işinde varsayılan Sol'dur. Kullanıcı GPT limitinin azaldığını söylediyse ya da Codex limit hatası verdiyse Sonnet'e geç. Claude limiti de azsa kullanıcıya sor.
4. Hiçbir sınıfa net oturmuyorsa bir seviye aşağıdaki modeli dene, sonuç yetersizse yukarı çık.
5. Opus'u sadece mimari karar satırında kullan. Tek başına kod yazdırmak için kullanma.
6. Planlama ve son kontrol her zaman Sonnet'te kalsın. Alt agent sonucunu kontrol etmeden kullanıcıya "bitti" deme.

## Nasıl çağrılır

**Claude tarafı:** Agent aracında `model` alanını ver.
- Haiku için `haiku`, Sonnet için `sonnet`, Opus için `opus`.

**GPT tarafı:** Codex CLI ile, yani terminalden:

```powershell
codex exec -m <model> --sandbox workspace-write "<görev>"
```

- Salt okuma işi (analiz, fikir alma) için `--sandbox read-only` kullan.
- Yüksek akıl yürütme için komuta `-c model_reasoning_effort=high` ekle.
- Model adlarını `-m` ile ver. Sol için `gpt-6.2-sol` çalıştığı görüldü. Luna'nın tam adını ilk kullanımda doğrula, tahmin etme. Hata verirse `codex --help` ve `/model` listesine bak.
- Görevi tek ve net yaz: hangi dosya, ne yapılacak, bitmiş sayılması için ne gerekir.

## Zor mimari karar akışı

1. Sorunu ve seçenekleri kısa yaz.
2. Aynı soruyu Opus'a (Agent, `model: opus`) ve Sol'a (`codex exec`, yüksek akıl yürütme, read-only) ayrı ayrı sor.
3. İki cevabı karşılaştır. Anlaştıkları yeri kabul et, ayrıldıkları yeri gerekçesiyle tart.
4. Gerekirse bir tur daha "şu itiraz var, ne diyorsun" diye sor. İkiden fazla tur yapma.
5. Sonnet kararı verir ve gerekçesini tek paragrafta kullanıcıya yazar.

## Limiti koruma kuralları

- Aynı işi iki modele verme (mimari karar hariç).
- Alt agent'a tüm projeyi okutma. Sadece ilgili dosyaları göster.
- Basit işi Sonnet ile kendin yapmak yerine Haiku veya Luna'ya devret.
- Alt agent başarısız olursa körlemesine tekrar deneme. Hatayı oku, görevi düzelt, bir kez daha dene.
