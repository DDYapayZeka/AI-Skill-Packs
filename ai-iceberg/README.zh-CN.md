[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · **简体中文** · [繁體中文](README.zh-TW.md)

# AI Iceberg：随滚动旋转的 3D 网站

[**下载技能包（ZIP）**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

我们制作 [derinedaliyoruz.tech](https://derinedaliyoruz.tech) 时使用的设计技能、示例提示词和检查清单。您可以改成自己的主题，用同样的方法制作网站。

> ℹ️ 包内的文本文件为土耳其语。使用前可以先让 Claude 翻译这些提示词。

## 包里有什么？

| 文件 | 用途 |
| --- | --- |
| `frontend-design.zip` | Anthropic 的免费设计技能，可直接上传到 Claude |
| `01-Ornek-Istekler.txt` | 从策划到发布，按顺序发送的 10 条提示词 |
| `02-Dil-Destegi.txt` | 可选提示词，为网站添加语言选择 |
| `03-Kontrol-Listesi.txt` | 花费点数之前、每个视频之后以及发布之前需要检查的事项 |

## 安装

1. 解压下载的 ZIP 文件。不要解压其中的 `frontend-design.zip`，它需要原样上传到 Claude。
2. 在 Claude 的 **Settings > Capabilities** 中开启代码执行和文件创建。
3. 如果侧边栏显示 **Plugins**，请进入 **Add > Upload plugin**；如果显示 **Customize**，请进入 **Skills > + > Create skill > Upload a skill**，然后选择 `frontend-design.zip`。如果菜单有变化，请查看 [Claude 帮助页面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。
4. 按照 [Higgsfield MCP 页面](https://higgsfield.ai/mcp)上的步骤把 Higgsfield 连接到 Claude，然后打开新的对话。
5. 按顺序发送 `01-Ornek-Istekler.txt` 中的提示词。

如果您使用 Claude Code，只需把 `frontend-design.zip` 中的文件夹解压到 `~/.claude/skills/`。把视频拆分成帧需要免费的 [FFmpeg](https://ffmpeg.org/download.html)。

## 须知

- 前三条提示词和修改环节不消耗点数。生成图像和视频会消耗点数，请每次都让 Claude 先告诉您价格。
- 在我们的网站上，七张图像、两段旋转和五段背景循环总共花费约 90 点。价格可能会变化。
- `frontend-design` 技能取自 [Anthropic 的仓库](https://github.com/anthropics/skills/tree/main/skills/frontend-design)，未作修改，采用 Apache 2.0 许可证。许可证文本在 ZIP 中。

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [所有技能包](../README.zh-CN.md)
