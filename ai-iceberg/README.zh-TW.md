[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · **繁體中文**

# AI Iceberg：隨滾動旋轉的 3D 網站

[**下載技能包（ZIP）**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

我們製作 [derinedaliyoruz.tech](https://derinedaliyoruz.tech) 時使用的設計技能、範例提示詞和檢查清單。您可以改成自己的主題，用同樣的方法製作網站。

> ℹ️ 包內的文字檔為土耳其文。使用前可以先讓 Claude 翻譯這些提示詞。

## 包裡有什麼？

| 檔案 | 用途 |
| --- | --- |
| `frontend-design.zip` | Anthropic 的免費設計技能，可直接上傳到 Claude |
| `01-Ornek-Istekler.txt` | 從策劃到發布，按順序發送的 10 條提示詞 |
| `02-Dil-Destegi.txt` | 可選提示詞，為網站新增語言選擇 |
| `03-Kontrol-Listesi.txt` | 花費點數之前、每個影片之後以及發布之前需要檢查的事項 |

## 安裝

1. 解壓縮下載的 ZIP 檔案。不要解壓縮其中的 `frontend-design.zip`，它需要原樣上傳到 Claude。
2. 在 Claude 的 **Settings > Capabilities** 中開啟程式碼執行和檔案建立。
3. 如果側邊欄顯示 **Plugins**，請進入 **Add > Upload plugin**；如果顯示 **Customize**，請進入 **Skills > + > Create skill > Upload a skill**，然後選擇 `frontend-design.zip`。如果選單有變化，請查看 [Claude 說明頁面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。
4. 按照 [Higgsfield MCP 頁面](https://higgsfield.ai/mcp)上的步驟把 Higgsfield 連接到 Claude，然後開啟新的對話。
5. 按順序發送 `01-Ornek-Istekler.txt` 中的提示詞。

如果您使用 Claude Code，只需把 `frontend-design.zip` 中的資料夾解壓縮到 `~/.claude/skills/`。把影片拆分成影格需要免費的 [FFmpeg](https://ffmpeg.org/download.html)。

## 須知

- 前三條提示詞和修改環節不消耗點數。生成圖片和影片會消耗點數，請每次都讓 Claude 先告訴您價格。
- 在我們的網站上，七張圖片、兩段旋轉和五段背景循環總共花費約 90 點。價格可能會變化。
- `frontend-design` 技能取自 [Anthropic 的儲存庫](https://github.com/anthropics/skills/tree/main/skills/frontend-design)，未作修改，採用 Apache 2.0 授權條款。授權條款全文在 ZIP 中。

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [所有技能包](../README.zh-TW.md)
