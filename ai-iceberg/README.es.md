[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: una web 3D que gira al desplazarte

[**Descargar el paquete (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

La habilidad de diseño, los prompts de ejemplo y la lista de comprobación que usamos para crear [derinedaliyoruz.tech](https://derinedaliyoruz.tech). Adáptalos a tu tema y crea una web con el mismo método.

> ℹ️ Los archivos de texto del paquete están en turco. Puedes pedirle a Claude que traduzca los prompts antes de usarlos.

## ¿Qué incluye el paquete?

| Archivo | ¿Para qué sirve? |
| --- | --- |
| `frontend-design.zip` | La habilidad de diseño gratuita de Anthropic, lista para subir a Claude |
| `01-Ornek-Istekler.txt` | 10 prompts para enviar en orden, desde el plan hasta la publicación |
| `02-Dil-Destegi.txt` | Prompt opcional que añade un selector de idioma a la web |
| `03-Kontrol-Listesi.txt` | Qué revisar antes de gastar créditos, después de cada vídeo y antes de publicar |

## Instalación

1. Descomprime el archivo ZIP que has descargado. No descomprimas el `frontend-design.zip` que hay dentro: se sube así a Claude.
2. En Claude, activa la ejecución de código y la creación de archivos en **Settings > Capabilities**.
3. Si en la barra lateral ves **Plugins**, ve a **Add > Upload plugin**; si ves **Customize**, ve a **Skills > + > Create skill > Upload a skill**. Después elige `frontend-design.zip`. Si los menús cambian, consulta la [página de ayuda de Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Conecta Higgsfield a Claude siguiendo los pasos de la [página de Higgsfield MCP](https://higgsfield.ai/mcp) y abre un chat nuevo.
5. Envía en orden los prompts de `01-Ornek-Istekler.txt`.

Si usas Claude Code, basta con extraer la carpeta de `frontend-design.zip` en `~/.claude/skills/`. Para separar el vídeo en fotogramas necesitas [FFmpeg](https://ffmpeg.org/download.html), que es gratuito.

## Conviene saber

- Los tres primeros prompts y las rondas de corrección no gastan créditos. Generar imágenes y vídeos sí: pide a Claude que te diga el precio cada vez.
- En nuestra web, siete imágenes, dos giros y cinco bucles de fondo costaron en total unos 90 créditos. Los precios pueden cambiar.
- La habilidad `frontend-design` procede sin cambios del [repositorio de Anthropic](https://github.com/anthropics/skills/tree/main/skills/frontend-design) y tiene licencia Apache 2.0. El texto de la licencia está dentro del ZIP.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Todos los paquetes](../README.es.md)
