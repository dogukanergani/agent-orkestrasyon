# agent-orkestrasyon

Claude Code skill'i. Alt agent çalıştırırken işin seviyesine ve kalan limite göre model seçer (Claude Haiku, Sonnet, Opus, onayla Fable; resim dosyaları için GPT). 100 dolarlık Claude (Max 5x) ve 20 dolarlık GPT paketine göre ayarlıdır. GPT, Claude limiti dolmak üzereyken onayla yedek olarak da kullanılır. Her işte hangi ajanın çalıştığını ve ne kadar limit harcandığını raporlar.

## Kurulum (Windows, PowerShell)

1. Skill'i kullanıcı skill klasörüne klonla:

   ```powershell
   git clone https://github.com/dogukanergani/agent-orkestrasyon.git "$env:USERPROFILE\.claude\skills\agent-orkestrasyon"
   ```

2. Codex CLI'ı kur ve giriş yap:

   ```powershell
   npm install -g @openai/codex
   codex
   ```

3. Limit okumak için [Win-CodexBar](https://github.com/nesszer/Win-CodexBar) CLI'ını indir (release sayfasındaki `CodexBarCLI-...-windows-x64.zip`, `.sha256` dosyasıyla hash'i doğrula) ve şuraya aç:

   ```
   %USERPROFILE%\Tools\codexbar-cli\bin\codexbar-cli.exe
   ```

4. Claude limitini okuması için bir kez izin ver (isteğe bağlı, kapalıyken skill senden `/usage` değerini ister):

   ```powershell
   & "$env:USERPROFILE\Tools\codexbar-cli\bin\codexbar-cli.exe" config claude-code-credentials allow
   ```

5. Claude Code'u yeniden başlat. Skill her projede görünür.

## Önerilen diğer skill'ler

Başkalarının yazdığı skill'lerin listesi ve kurulum komutları: [SKILLS.md](SKILLS.md)

## Güncelleme

```powershell
git -C "$env:USERPROFILE\.claude\skills\agent-orkestrasyon" pull
```
