[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)** · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: um site 3D que gira conforme você rola a página

[**Baixar o pacote (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

A skill de design, os prompts de exemplo e a lista de verificação que usamos para criar o [derinedaliyoruz.tech](https://derinedaliyoruz.tech). Adapte ao seu tema e crie um site com o mesmo método.

> ℹ️ Os arquivos de texto do pacote estão em turco. Você pode pedir ao Claude que traduza os prompts antes de usá-los.

## O que vem no pacote?

| Arquivo | Para que serve? |
| --- | --- |
| `frontend-design.zip` | A skill de design gratuita da Anthropic, pronta para enviar ao Claude |
| `01-Ornek-Istekler.txt` | 10 prompts para enviar em ordem, do plano até a publicação |
| `02-Dil-Destegi.txt` | Prompt opcional que adiciona a escolha de idioma ao site |
| `03-Kontrol-Listesi.txt` | O que conferir antes de gastar créditos, depois de cada vídeo e antes de publicar |

## Instalação

1. Descompacte o arquivo ZIP baixado. Não descompacte o `frontend-design.zip` que está dentro dele; ele é enviado ao Claude assim mesmo.
2. No Claude, ative a execução de código e a criação de arquivos em **Settings > Capabilities**.
3. Se aparecer **Plugins** na barra lateral, vá em **Add > Upload plugin**; se aparecer **Customize**, vá em **Skills > + > Create skill > Upload a skill**. Depois escolha `frontend-design.zip`. Se os menus mudarem, veja a [página de ajuda do Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Conecte o Higgsfield ao Claude seguindo as etapas da [página do Higgsfield MCP](https://higgsfield.ai/mcp) e abra uma nova conversa.
5. Envie em ordem os prompts de `01-Ornek-Istekler.txt`.

Se você usa o Claude Code, basta extrair a pasta de `frontend-design.zip` em `~/.claude/skills/`. Para separar o vídeo em quadros é preciso o [FFmpeg](https://ffmpeg.org/download.html), que é gratuito.

## Bom saber

- Os três primeiros prompts e as rodadas de correção não gastam créditos. Gerar imagens e vídeos gasta: peça ao Claude que informe o preço a cada vez.
- No nosso site, sete imagens, dois giros e cinco loops de fundo custaram cerca de 90 créditos no total. Os preços podem mudar.
- A skill `frontend-design` vem sem alterações do [repositório da Anthropic](https://github.com/anthropics/skills/tree/main/skills/frontend-design) e tem licença Apache 2.0. O texto da licença está dentro do ZIP.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Todos os pacotes](../README.pt-BR.md)
