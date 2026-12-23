[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg : un site 3D qui tourne au défilement

[**Télécharger le pack (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

Le skill de design, les exemples de prompts et la liste de contrôle utilisés pour créer [derinedaliyoruz.tech](https://derinedaliyoruz.tech). Adaptez-les à votre sujet et créez un site avec la même méthode.

> ℹ️ Les fichiers texte du pack sont en turc. Vous pouvez demander à Claude de traduire les prompts avant de les utiliser.

## Que contient le pack ?

| Fichier | À quoi sert-il ? |
| --- | --- |
| `frontend-design.zip` | Le skill de design gratuit d'Anthropic, prêt à être importé dans Claude |
| `01-Ornek-Istekler.txt` | 10 prompts à envoyer dans l'ordre, du plan à la publication |
| `02-Dil-Destegi.txt` | Prompt facultatif qui ajoute un choix de langue au site |
| `03-Kontrol-Listesi.txt` | Ce qu'il faut vérifier avant de dépenser des crédits, après chaque vidéo et avant la publication |

## Installation

1. Décompressez le fichier ZIP téléchargé. Ne décompressez pas le fichier `frontend-design.zip` qu'il contient : il s'importe tel quel dans Claude.
2. Dans Claude, activez l'exécution de code et la création de fichiers dans **Settings > Capabilities**.
3. Si la barre latérale affiche **Plugins**, allez dans **Add > Upload plugin** ; si elle affiche **Customize**, allez dans **Skills > + > Create skill > Upload a skill**. Choisissez ensuite `frontend-design.zip`. Si les menus changent, consultez la [page d'aide de Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Connectez Higgsfield à Claude en suivant les étapes de la [page Higgsfield MCP](https://higgsfield.ai/mcp), puis ouvrez une nouvelle conversation.
5. Envoyez dans l'ordre les prompts de `01-Ornek-Istekler.txt`.

Avec Claude Code, il suffit d'extraire le dossier de `frontend-design.zip` dans `~/.claude/skills/`. Pour découper la vidéo en images, il faut [FFmpeg](https://ffmpeg.org/download.html), qui est gratuit.

## Bon à savoir

- Les trois premiers prompts et les tours de correction ne consomment pas de crédits. La génération d'images et de vidéos en consomme : demandez à chaque fois le prix à Claude.
- Pour notre site, sept images, deux rotations et cinq boucles d'arrière-plan ont coûté environ 90 crédits au total. Les prix peuvent changer.
- Le skill `frontend-design` provient sans modification du [dépôt d'Anthropic](https://github.com/anthropics/skills/tree/main/skills/frontend-design), sous licence Apache 2.0. Le texte de la licence est dans le ZIP.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Tous les packs](../README.fr.md)
