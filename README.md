# idipmotion

Skill Claude untuk membuat video animasi narasi (`final.mp4`) dari 99 style berbasis kode.

Alur: **pilih style (1–99) → naskah sendiri atau 5 ide topik → suara ElevenLabs atau rekaman sendiri → analisa → render final.mp4**

## Pasang
- **Claude (claude.ai / app):** download [`idipmotion-skill.zip`](idipmotion-skill.zip) lalu upload di Settings → Skills.
- **Claude Code:** salin `skills/idipmotion/` ke `~/.claude/skills/idipmotion/`.

## Dasar
Mesin style, render, dan audio memakai pustaka [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) (diunduh otomatis saat pertama dipakai). Panduan style di sana berlisensi CC BY-NC 4.0 dan kodenya MIT. Periksa LICENSE mereka sebelum memakai untuk keperluan komersial.

Butuh: Node 20+, ffmpeg 7+, Python 3.11+.
