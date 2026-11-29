---
name: agent-orkestrasyon
description: Alt agent çalıştırırken işin seviyesine ve kalan limite göre model seçer (Claude Haiku, Sonnet, Opus, gerekirse Fable; resim için GPT). Kullanıcı agent, alt agent, paralel iş veya orkestrasyon istediğinde, resim üretmek gerektiğinde ya da bir işi başka modele devretmek gerektiğinde kullan. Ayrıca herhangi bir git push yapmadan önce repo, GitHub kullanıcısı, commit yazarı ve e-posta bilgisini yazmak için kullan. 100 dolarlık Claude (Max 5x) ve 20 dolarlık GPT paketine göre ayarlıdır.
---

# Agent orkestrasyonu (Claude 100$ + GPT 20$ sürümü)

Claude tarafında 100 dolarlık paket (Max 5x), GPT tarafında 20 dolarlık paket var. **İşlerin neredeyse hepsi Claude'da yapılır.** GPT iki iş için kullanılır: resim üretmek ve Claude limiti dolmak üzereyken yedek olmak.

## Model seçim tablosu

| İş seviyesi | Model |
|---|---|
| Basit veri temizliği, biçim düzeltme, toplu yeniden adlandırma, basit dönüştürme | **Claude Haiku 5.5** |
| Orta seviye iş (endpoint, veritabanı sorgusu, script, hata ayıklama) | **Claude Sonnet 5.5** |
| Üst seviye iş (çok dosyalı değişiklik, zor hata, performans) | **Claude Opus 5.5** |
| Kontrol, plan, kod inceleme, sonuçları birleştirme | **Claude Sonnet 5.5** (ana oturum) |
| Kodla yapılan görsel (SVG, HTML/CSS tasarım, diyagram, grafik) | **Claude Sonnet 5.5**, zor tasarımda **Opus 5.5** |
| Resim dosyası üretme (PNG/JPG, illüstrasyon, fotoğraf gibi görsel, logo taslağı) | **GPT** (Codex ile, resim üretme özelliği) |
| Teknik ve zor mimari karar | **Claude Opus 5.5** |
| Opus'un yetmediği en zor iş | **Claude Fable 5.2**, sadece kullanıcı onay verirse |

Kurallar:
- **Fable'ı kullanıcıya sormadan çalıştırma.** Önce neden Opus'un yetmediğini tek cümleyle yaz, onay bekle.
- **GPT'ye kod, backend veya analiz işi verme.** Tek istisna aşağıdaki limit yedeği kuralıdır.
- **Astra kullanma.**

## GPT limit yedeği

- Claude'un haftalık kullanımı %85'i geçtiyse işi kendin GPT'ye kaydırma. Kullanıcıya sor: Claude limiti yüzde kaç, iş ne, GPT'de hangi model önerdiğin. Cevabı bekle.
- Onay gelirse sadece basit ve orta seviye işleri GPT'ye ver: basit iş için **GPT Luna**, orta iş için **GPT Sol**. Planlama ve son kontrol yine Claude'da kalır.
- GPT limiti de %85'i geçtiyse kullanıcıya iki tarafın durumunu yaz ve ne yapılacağını sor.

## Raporlama (her işte zorunlu)

Her işe başlarken, işi devretmeden önce kullanıcıya şu kısa bloğu yaz:

```
İş: <ne yapılacak, tek cümle>
Seviye: <basit / orta / üst / görsel / resim / mimari karar>
Ajan: <model adı ve kim çalıştırıyor, örn. Claude Haiku 5.5 (Agent), GPT (Codex, resim)>
Neden bu model: <tek cümle, gerekirse limit durumu>
```

İş bitince şunu da yaz:

```
Harcanan limit: <Claude: önce %X → sonra %Y, GPT: önce %X → sonra %Y>
```

- Limitleri işten önce ve sonra şu komutlarla oku, farkı yaz:

  ```powershell
  & "$env:USERPROFILE\Tools\codexbar-cli\bin\codexbar-cli.exe" usage -p claude --json
  & "$env:USERPROFILE\Tools\codexbar-cli\bin\codexbar-cli.exe" usage -p codex --json
  ```

  Çıktıda `usage.primary.used_percent` 5 saatlik pencere, `usage.secondary.used_percent` haftalık penceredir. İkisini de yaz, reset zamanını (`resets_at` veya `reset_description`) ekle.
- GPT hiç kullanılmadıysa GPT limitini okumana gerek yok. Rapora "GPT: kullanılmadı" yaz.
- Claude limiti hata verirse uydurma. Bir kez daha dene, yine olmazsa "Claude limiti okunamadı" yaz ve kullanıcıdan `/usage` değerini iste.
- CLI hiç çalışmazsa "Limit okunamadı" yaz ve alt agent'ın bildirdiği token sayısını ver.
- Alt agent sayısı kadar çağrı yapma: limit okumayı işten önce bir kez, sonra bir kez yap.
- Birden fazla ajan çalıştıysa her biri için ayrı satır yaz.

## Karar sırası

1. İşi sınıflandır: basit mi, orta mı, üst mü, görsel mi, resim mi, mimari karar mı?
2. Resim dosyası gerekiyorsa GPT'ye ver. Kodla çizilebilecek bir görselse (SVG, HTML, diyagram) Claude'da kalsın.
3. Diğer işlerde tablodaki Claude modelini seç. Claude limiti %85'i geçtiyse önce "GPT limit yedeği" bölümüne bak.
4. Hiçbir sınıfa net oturmuyorsa bir seviye aşağıdaki modeli dene, sonuç yetersizse yukarı çık.
5. Opus yetmezse Fable için kullanıcıdan onay iste.
6. Planlama ve son kontrol her zaman Sonnet'te kalsın. Alt agent sonucunu kontrol etmeden kullanıcıya "bitti" deme.

## Nasıl çağrılır

**Claude tarafı:** Agent aracında `model` alanını ver.
- Haiku için `haiku`, Sonnet için `sonnet`, Opus için `opus`, Fable için `fable`.

**GPT tarafı (resim):** Codex CLI ile, terminalden:

```powershell
codex exec --sandbox workspace-write "<resim tarifi>. Resmi <klasör>\<dosya>.png olarak kaydet."
```

- Codex'te resim üretme özelliği açık olmalı. Kontrol: `codex features list` çıktısında `image_generation` satırı `true` olmalı.
- Tarifi net yaz: konu, stil, renkler, boyut veya oran, arka plan, resmin içinde yazı olacaksa yazının kendisi.
- Resim gelince dosyanın gerçekten oluştuğunu kontrol et ve kullanıcıya yolunu ver.

**GPT tarafı (limit yedeği, sadece onayla):**

```powershell
codex exec -m <model> --sandbox workspace-write "<görev>"
```

- Salt okuma işi için `--sandbox read-only` kullan.
- Sol için `gpt-6.2-sol` çalıştığı görüldü. Luna'nın tam adını ilk kullanımda doğrula, tahmin etme. Hata verirse `codex --help` ve `/model` listesine bak.
- Görevi tek ve net yaz: hangi dosya, ne yapılacak, bitmiş sayılması için ne gerekir.

## Zor mimari karar akışı

1. Sorunu ve seçenekleri kısa yaz.
2. Soruyu Opus'a sor (Agent, `model: opus`).
3. Cevap net değilse ya da önemli bir risk varsa bir tur "şu itiraz var, ne diyorsun" diye sor. İkiden fazla tur yapma.
4. Opus da emin değilse kullanıcıya Fable'a sormayı öner, onay gelirse aynı soruyu Fable'a sor.
5. Sonnet kararı verir ve gerekçesini tek paragrafta kullanıcıya yazar.

## GitHub'a push öncesi kimlik bilgisi (zorunlu)

Herhangi bir `git push` (ya da `gh repo create --push`) yapmadan önce, push edilecek bir şey varsa şu bilgileri kullanıcıya yaz. Bilgileri tahminle değil, aşağıdaki komutlarla oku.

```
Repo: <sahip/repo-adı>, <public veya private>
GitHub kullanıcı adı: <gh ile giriş yapılmış hesap>
Push eden: <git user.name>
E-posta: <git user.email>
Push edilecek commit'ler (yazar / commit eden / e-postalar):
  <kısa sha> <yazar adı> <yazar e-posta> | <commit eden adı> <commit eden e-posta> | <mesaj>
Push edilecek dosyalar: <dosya listesi>
```

Komutlar (PowerShell):

```powershell
git remote get-url origin
& 'C:\Program Files\GitHub CLI\gh.exe' auth status
& 'C:\Program Files\GitHub CLI\gh.exe' repo view --json nameWithOwner,visibility
git config user.name
git config user.email
git log @{u}..HEAD --format='%h %an <%ae> | %cn <%ce> | %s'
git diff --stat @{u}..HEAD
```

- `@{u}` yoksa (ilk push) `git log --format=...` ile tüm commit'leri, `git ls-files` ile dosyaları listele.
- `gh` komutunda `--jq` argümanı PowerShell 5.1'de boşluk yüzünden bozulur. `--jq` yerine çıktıyı `ConvertFrom-Json` ile oku.
- **Uyuşmazlık varsa push etme, kullanıcıya sor.** Uyuşmazlık: commit yazarının adı ya da e-postası GitHub hesabıyla (kullanıcı adı veya `...@users.noreply.github.com`) örtüşmüyorsa; repo public ve e-posta gerçek bir adres gösteriyorsa; bu repo için yerel (`--local`) kimlik tanımlı değilse.
- Bu bilgi, public repo'da başka birinin adının ya da e-postasının yanlışlıkla yayınlanmasını önlemek için istenir. Genel `git config --global` kimliği başka birine (örneğin müşteriye) ait olabilir.
- Her push'ta yeniden yaz. Önceki bir onay sonraki push'a geçmez.

## Limiti koruma kuralları

- Aynı işi iki modele verme.
- Alt agent'a tüm projeyi okutma. Sadece ilgili dosyaları göster.
- Basit işi Sonnet ile kendin yapmak yerine Haiku'ya devret.
- Alt agent başarısız olursa körlemesine tekrar deneme. Hatayı oku, görevi düzelt, bir kez daha dene.
