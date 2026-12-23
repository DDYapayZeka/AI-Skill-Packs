[Türkçe](README.md) · **English** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: a 3D site that turns as you scroll

[**Download the pack (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

The design skill, sample prompts and checklist we used to build [derinedaliyoruz.tech](https://derinedaliyoruz.tech). Adapt them to your own topic and build a site the same way.

> ℹ️ The text files in the package are in Turkish. You can ask Claude to translate the prompts before you use them.

## What's in the pack?

| File | What is it for? |
| --- | --- |
| `frontend-design.zip` | Anthropic's free design skill, ready to upload to Claude |
| `01-Ornek-Istekler.txt` | 10 prompts to send in order, from the plan to publishing |
| `02-Dil-Destegi.txt` | Optional prompt that adds a language picker to the site |
| `03-Kontrol-Listesi.txt` | What to check before spending credits, after each video and before publishing |

## Setup

1. Unzip the file you downloaded. Do not unzip the `frontend-design.zip` inside it; you will upload it to Claude as it is.
2. In Claude, turn on code execution and file creation under **Settings > Capabilities**.
3. If you see **Plugins** in the sidebar, use **Add > Upload plugin**; if you see **Customize**, use **Skills > + > Create skill > Upload a skill**. Then choose `frontend-design.zip`. If the menus have changed, see [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Connect Higgsfield to Claude with the steps on the [Higgsfield MCP page](https://higgsfield.ai/mcp) and open a new chat.
5. Send the prompts in `01-Ornek-Istekler.txt` in order.

If you use Claude Code, just extract the folder inside `frontend-design.zip` into `~/.claude/skills/`. Splitting the video into frames needs [FFmpeg](https://ffmpeg.org/download.html), which is free.

## Good to know

- The first three prompts and the revision rounds use no credits. Generating images and videos does, so have Claude tell you the price each time.
- On our site, seven images, two rotations and five background loops cost about 90 credits in total. Prices may change.
- The `frontend-design` skill is taken unmodified from [Anthropic's repository](https://github.com/anthropics/skills/tree/main/skills/frontend-design) and is licensed under Apache 2.0. The licence text is inside the ZIP.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [All packs](../README.en.md)
