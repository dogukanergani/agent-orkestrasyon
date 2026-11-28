# agent-orkestrasyon

Claude Code skill'i. Alt agent Ã§alÄ±ÅŸtÄ±rÄ±rken iÅŸin seviyesine ve kalan limite gÃ¶re model seÃ§er (GPT Luna / Claude Haiku, GPT Sol, Claude Sonnet, Claude Opus). 20 dolarlÄ±k GPT ve Claude paketlerine gÃ¶re ayarlÄ±dÄ±r. Her iÅŸte hangi ajanÄ±n Ã§alÄ±ÅŸtÄ±ÄŸÄ±nÄ± ve ne kadar limit harcandÄ±ÄŸÄ±nÄ± raporlar.

## Kurulum (Windows, PowerShell)

1. Skill'i kullanÄ±cÄ± skill klasÃ¶rÃ¼ne klonla:

   ```powershell
   git clone https://github.com/dogukanergani/agent-orkestrasyon.git "$env:USERPROFILE\.claude\skills\agent-orkestrasyon"
   ```

2. Codex CLI'Ä± kur ve giriÅŸ yap:

   ```powershell
   npm install -g @openai/codex
   codex
   ```

3. Limit okumak iÃ§in [Win-CodexBar](https://github.com/nesszer/Win-CodexBar) CLI'Ä±nÄ± indir (release sayfasÄ±ndaki `CodexBarCLI-...-windows-x64.zip`, `.sha256` dosyasÄ±yla hash'i doÄŸrula) ve ÅŸuraya aÃ§:

   ```
   %USERPROFILE%\Tools\codexbar-cli\bin\codexbar-cli.exe
   ```

4. Claude limitini okumasÄ± iÃ§in bir kez izin ver (isteÄŸe baÄŸlÄ±, kapalÄ±yken skill senden `/usage` deÄŸerini ister):

   ```powershell
   & "$env:USERPROFILE\Tools\codexbar-cli\bin\codexbar-cli.exe" config claude-code-credentials allow
   ```

5. Claude Code'u yeniden baÅŸlat. Skill her projede gÃ¶rÃ¼nÃ¼r.

## GÃ¼ncelleme

```powershell
git -C "$env:USERPROFILE\.claude\skills\agent-orkestrasyon" pull
```
