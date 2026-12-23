[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · **Bahasa Indonesia** · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: situs 3D yang berputar saat digulir

[**Unduh paket (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

Skill desain, contoh prompt, dan daftar periksa yang kami pakai untuk membuat [derinedaliyoruz.tech](https://derinedaliyoruz.tech). Sesuaikan dengan topik Anda dan buat situs dengan cara yang sama.

> ℹ️ File teks di dalam paket berbahasa Turki. Anda bisa meminta Claude menerjemahkan prompt sebelum memakainya.

## Apa isi paketnya?

| File | Untuk apa? |
| --- | --- |
| `frontend-design.zip` | Skill desain gratis dari Anthropic, siap diunggah ke Claude |
| `01-Ornek-Istekler.txt` | 10 prompt yang dikirim berurutan, dari rencana sampai publikasi |
| `02-Dil-Destegi.txt` | Prompt opsional untuk menambahkan pilihan bahasa ke situs |
| `03-Kontrol-Listesi.txt` | Hal yang perlu diperiksa sebelum memakai kredit, setelah setiap video, dan sebelum publikasi |

## Pemasangan

1. Ekstrak file ZIP yang Anda unduh. Jangan ekstrak `frontend-design.zip` di dalamnya; file itu diunggah ke Claude apa adanya.
2. Di Claude, aktifkan eksekusi kode dan pembuatan file di **Settings > Capabilities**.
3. Jika di bilah samping terlihat **Plugins**, buka **Add > Upload plugin**; jika terlihat **Customize**, buka **Skills > + > Create skill > Upload a skill**. Lalu pilih `frontend-design.zip`. Jika menunya berubah, lihat [halaman bantuan Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
4. Hubungkan Higgsfield ke Claude dengan langkah di [halaman Higgsfield MCP](https://higgsfield.ai/mcp), lalu buka chat baru.
5. Kirim prompt di `01-Ornek-Istekler.txt` secara berurutan.

Jika memakai Claude Code, cukup ekstrak folder di dalam `frontend-design.zip` ke `~/.claude/skills/`. Untuk memecah video menjadi frame dibutuhkan [FFmpeg](https://ffmpeg.org/download.html), gratis.

## Perlu diketahui

- Tiga prompt pertama dan putaran perbaikan tidak memakai kredit. Pembuatan gambar dan video memakainya, jadi minta Claude menyebutkan harganya setiap kali.
- Di situs kami, tujuh gambar, dua putaran, dan lima loop latar menghabiskan total sekitar 90 kredit. Harga bisa berubah.
- Skill `frontend-design` diambil tanpa perubahan dari [repositori Anthropic](https://github.com/anthropics/skills/tree/main/skills/frontend-design) dan berlisensi Apache 2.0. Teks lisensinya ada di dalam ZIP.

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [Semua paket](../README.id.md)
