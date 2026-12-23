[Türkçe](README.md) · [English](README.en.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: eine 3D-Website, die sich beim Scrollen dreht

[**Paket herunterladen (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

Der Design-Skill, die Beispiel-Prompts und die Checkliste, mit denen wir [derinedaliyoruz.tech](https://derinedaliyoruz.tech) gebaut haben. Passen Sie alles an Ihr Thema an und bauen Sie auf demselben Weg eine eigene Website.

> ℹ️ Die Textdateien im Paket sind auf Türkisch. Sie können die Prompts vor der Verwendung von Claude übersetzen lassen.

## Was ist im Paket?

| Datei | Wozu dient sie? |
| --- | --- |
| `frontend-design.zip` | Der kostenlose Design-Skill von Anthropic, bereit zum Hochladen in Claude |
| `01-Ornek-Istekler.txt` | 10 Prompts in fester Reihenfolge, vom Plan bis zur Veröffentlichung |
| `02-Dil-Destegi.txt` | Optionaler Prompt für eine Sprachauswahl auf der Website |
| `03-Kontrol-Listesi.txt` | Was vor dem Ausgeben von Credits, nach jedem Video und vor der Veröffentlichung zu prüfen ist |

## Installation

1. Entpacken Sie die heruntergeladene ZIP-Datei. Die darin enthaltene `frontend-design.zip` nicht entpacken, sie wird so in Claude hochgeladen.
2. Schalten Sie in Claude unter **Settings > Capabilities** die Codeausführung und Dateierstellung ein.
3. Sehen Sie in der Seitenleiste **Plugins**, gehen Sie auf **Add > Upload plugin**; sehen Sie **Customize**, gehen Sie auf **Skills > + > Create skill > Upload a skill**. Wählen Sie dann `frontend-design.zip`. Falls sich die Menüs ändern, hilft die [Hilfeseite von Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Verbinden Sie Higgsfield mit Claude nach den Schritten auf der [Higgsfield-MCP-Seite](https://higgsfield.ai/mcp) und öffnen Sie einen neuen Chat.
5. Senden Sie die Prompts aus `01-Ornek-Istekler.txt` der Reihe nach.

Mit Claude Code genügt es, den Ordner aus `frontend-design.zip` nach `~/.claude/skills/` zu entpacken. Zum Zerlegen der Videos in Einzelbilder brauchen Sie [FFmpeg](https://ffmpeg.org/download.html), es ist kostenlos.

## Gut zu wissen

- Die ersten drei Prompts und die Korrekturrunden verbrauchen keine Credits. Bild- und Videoerzeugung schon, lassen Sie sich den Preis jedes Mal von Claude nennen.
- Bei unserer Website kosteten sieben Bilder, zwei Drehungen und fünf Hintergrundschleifen zusammen etwa 90 Credits. Preise können sich ändern.
- Der Skill `frontend-design` stammt unverändert aus dem [Repository von Anthropic](https://github.com/anthropics/skills/tree/main/skills/frontend-design) und steht unter Apache 2.0. Der Lizenztext liegt in der ZIP-Datei.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Alle Pakete](../README.de.md)
