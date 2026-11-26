---
name: idipmotion
description: Bikin video animasi narasi final.mp4 dari 99 style kode: pilih style, naskah sendiri atau 5 ide topik, suara ElevenLabs atau rekaman sendiri, analisa, render.
---

# idipmotion

Studio video naratif berbasis kode. Mesin gambar, musik, dan render memakai pustaka style Lemo-Opuscar (github.com/lemomo-ai/lemo-opuscar), tapi **alur kerjanya milik idipmotion**: lima tahap berurutan di bawah ini, selalu dalam bahasa user (default Bahasa Indonesia).

Alur: **Setup diam-diam → 1. Pilih style → 2. Naskah → 3. Suara → 4. Analisa → 5. Generate final.mp4**

Jangan loncat tahap. Setiap tahap yang butuh jawaban user ditanyakan sekali, lalu lanjut.

---

## Tahap 0 — Setup (diam-diam, jangan tunggu)

Jalankan di awal, tanpa menunggu user:

```sh
S=$HOME/lemo-opuscar/plugin/skills/lemo-opuscar/scripts/setup.sh
if [ ! -f "$S" ]; then
  mkdir -p "$HOME/.idipmotion" && rm -rf /tmp/idip-boot
  git clone --quiet --depth 1 --filter=blob:none --no-checkout https://github.com/lemomo-ai/lemo-opuscar.git /tmp/idip-boot
  git -C /tmp/idip-boot show HEAD:plugin/skills/lemo-opuscar/scripts/setup.sh > "$HOME/.idipmotion/setup.sh"
  rm -rf /tmp/idip-boot; S=$HOME/.idipmotion/setup.sh
fi
sh "$S"
```

- Baris terakhir mencetak `LIB=<path>`. Simpan itu. Mulai sekarang `SETUP="$LIB/plugin/skills/lemo-opuscar/scripts/setup.sh"`.
- Langsung jalankan `sh "$SETUP" deps voice` **di background** (butuh beberapa menit; voice = faster-whisper untuk analisa audio).
- Kalau setup melaporkan Node 20+, ffmpeg 7+, atau Python 3.11+ belum ada, sampaikan ke user sekali di Tahap 3 bersama pertanyaan lain. Jangan install software sistem sendiri.
- Baca `$LIB/AGENTS.md`, `$LIB/DIRECTOR.md`, `$LIB/TECHNIQUE.md` dan `$LIB/core/README.md` sebelum produksi (Tahap 5). Aturan teknis & penyutradaraan di sana tetap berlaku, **kecuali urutan tanya-jawabnya**: urutan idipmotion di file ini yang menang.

Mode skill (dari skill asli, tetap berlaku):

| | |
|---|---|
| Folder proyek | `<nama>/` di folder kerja user (huruf kecil, angka, tanda hubung). Di mana pun panduan menulis `films/<name>/`, baca: folder ini |
| Menjalankan tool | dari `$LIB`, dengan path absolut proyek: `cd "$LIB" && node core/render/still.mjs "<proyek>" 1.5 3` |
| File pustaka di halaman | URL absolut: `/core/lib.js`, `/node_modules/three/…` (proyek disajikan di `/@film/`) |
| File pustaka di script & `build.sh` | `$LIB/…`, dengan `LIB=<path>` di baris atas `build.sh`; jangan `../..` |
| Sumber demo | `sh "$SETUP" demo <slug>` — hanya **setelah** `TREATMENT.md` ditulis, untuk mempelajari teknik, bukan cerita. Style Edit & Documentary boleh lebih awal untuk tool materialnya |

---

## Tahap 1 — Pilih style (selalu pertama)

Pesan pertama ke user: sapaan satu kalimat, lalu **tampilkan seluruh 99 style di bawah ini apa adanya** (bernomor, per kategori, jangan dipotong/digabung/diganti nama), tautan galeri demo, lalu minta user **ketik nomor atau nama style**. Pertanyaannya teks biasa, bukan AskUserQuestion (pilihannya terlalu sedikit untuk 99 style).

Kalau user sudah punya style sendiri di `~/lemo-my-styles/README.md`, tampilkan dulu di atas daftar dengan judul "Style saya".

Galeri (semua style punya film demo): https://lemomo-ai.github.io/lemo-opuscar/

<!-- daftar-style:mulai -->
**🎬 Edit & Dokumenter** — dipotong dari footage/arsip nyata
1. Caption News — berita sosial, penjelasan laporan
2. 1920s Newsreel — kisah sejarah, era & tren lama
3. Live Countdown Split-screen — peluncuran, hitung mundur
4. City Symphony — film kota, montase musik
5. Visual Investigation — rekonstruksi kejadian, cek fakta
6. Constructivist Montage — sejarah industri, kerja kolektif
7. Sports Telestrator — analisis olahraga, rekap pertandingan
8. Broadcast News Package — rangkuman berita, update pasar

**🎨 Lukisan & Ilustrasi**
9. Crayon Picture Book — buku cerita anak, dongeng tidur
10. Watercolor Brush — dokumenter alam, travel, sains
11. Impasto Oil Painting — video musik, seni budaya, iklan emosional
12. Urban Sketch · Pen & Wash — kota & perjalanan, arsitektur
13. Colored-Pencil Science Illustration — penampang sains alam, struktur tersembunyi

**✏️ Sketsa & Papan**
14. One-line Drawing — kisah brand, momen hidup, iklan minimalis
15. Whiteboard Explainer — penjelasan, kursus online, sains
16. Chalkboard — asal-usul kata, mitos vs fakta, pelajaran
17. Sketchnote — catatan kuliah, ringkasan satu halaman
18. Stick-figure Explainer — sains, jaringan & ide sosial, perbandingan data
19. Tablet Sketch Explainer — makanan & minuman, cara membuat
20. Marker on Paper — pembahasan soal, pelajaran sains

**🏮 Kerajinan Tradisional**
21. Chinese Ink Wash — silat/wuxia, puisi, budaya
22. Shadow Puppetry — mitos & cerita rakyat, warisan budaya
23. Ukiyo-e — travel, budaya Jepang
24. Red Paper-cut — Imlek, ucapan perayaan
25. Paper-cut Lightbox — perjalanan, perpisahan, kisah tempat
26. Stained Glass — legenda, kisah hari raya
27. Gilded Illumination — fabel, kisah asal-usul

**🖨️ Cetak & Grafis Cetak**
28. Risograph Print — brand indie, zine, gaya hidup
29. Halftone Dossier — humor, konten hewan, video pendek
30. Woodcut Print — cerita rakyat, trailer buku
31. Copperplate Engraving — label museum, sains, sejarah brand
32. Silkscreen Travel Poster — panduan destinasi, pariwisata
33. Scratchboard Long Take — perjalanan, satwa liar, lanskap
34. Pop Art — benda sehari-hari, poster produk
35. Vintage Engraving Collage — sejarah suatu benda, esai ala majalah

**🔤 Grafis & Tipografi**
36. Swiss Motion Graphics — identitas brand, acara
37. 60s Spy Title Sequence — opening, trailer
38. Art Deco — kemewahan, gala, undangan
39. Pictogram Motion — layanan publik, cerita kota lewat simbol
40. Bauhaus Shapes — ekonomi & keuangan, mekanisme
41. Scale Zoom Explainer — sains skala & ukuran, kelas
42. Text Flash Cuts ✦ — trailer suspense, film manifesto
43. Silhouette Rhythm — video musik, olahraga, festival

**📐 Diagram Garis**
44. Blueprint — teknik, peluncuran hardware
45. Isometric Infographic — penjelasan proses, rantai pasok
46. Exploded Teardown — bongkar produk, spesifikasi
47. Line-Art Cutaway — penampang hardware, edukasi sains
48. Color-Coded Mechanism — cara kerja mesin
49. Instruction Manual Art — panduan rakit, instruksi keselamatan
50. Pen Plotter — peta & medan, data generatif
51. Assembly-Line Diagram — cara kerja proses, biologi & medis

**🐭 Kartun**
52. 1930s Rubber Hose Cartoon — makanan, iklan retro, anak
53. 80s Cel Anime — video musik, nostalgia
54. Sci-Fi Sitcom Toon — komedi, brand teknologi
55. Mid-century Cartoon — panduan setup, how-to
56. Comic History Cartoon ✦ — perubahan wilayah dalam sejarah, geopolitik ringan
57. Manga Panels ✦ — video musik, peluncuran produk

**🎮 Game**
58. 16-bit Pixel RPG — trailer game, nostalgia
59. 2.5D Pixel Art — fantasi, film cerita
60. Microgame Frenzy — onboarding, video pendek
61. Rhythm Game Show — linimasa teknologi, kilas balik tahunan

**📼 Film & Pita**
62. CRT ASCII Terminal — developer, sci-fi
63. 1920s Silent Film — komedi, brand retro
64. Liminal Found Footage — horor, misteri
65. Scratch Film — kisah dalam gelap, cahaya & bayangan
66. Double Exposure — film brand/kota, opening dokumenter

**🖥️ Layar & Antarmuka**
67. Dark Tech Keynote — peluncuran produk, SaaS
68. Mascot Screencast — tutorial produk, fitur baru
69. Sci-fi Hologram HUD — spesifikasi, pameran
70. Tabletop App Flythrough — penjelasan aplikasi, alur kerja
71. Spreadsheet Film — literasi data, keuangan
72. 1-bit Dither — sejarah media, sinyal, malam & antariksa

**✨ Cahaya & Garis**
73. Circuit Board — energi, perangkat
74. Firefly Pointillism — dongeng, alam malam
75. Flow-field Wind Lines — badai, cuaca, arus laut
76. Oscilloscope Math — matematika & fisika, sinyal
77. Neon Tubes — pembukaan toko, musik city-pop, malam kota

**🧱 3D & Miniatur**
78. Brick Toy — mainan & anak, antariksa
79. Paper Pop-up Book — buku anak, film cerita
80. Tilt-Shift Miniature — promosi kota, properti, transportasi
81. Low-poly Isometric Island — world building, konten santai
82. Glass Product Render — peluncuran produk, kecantikan
83. Memphis Diorama — hero web, musim
84. Isometric People Scene — aturan sehari-hari, antrean, perbandingan
85. Crayon World 3D — cerita pendek, penghormatan, perjalanan

**🔬 Instrumen & Bukti**
86. Satellite Briefing — iklim, geografi, berita
87. Engineering Briefing Board — teknik, perbandingan opsi
88. LiDAR Survey — warisan budaya, lingkungan
89. Under the Microscope — biomedis, sains material
90. Archive Light Table — sejarah brand, kisah arsip
91. Security X-ray — pemeriksaan bandara, isi produk
92. Radar Sweep Documentary — sejarah sains, arkeologi, astronomi
93. Thermal Camera — inspeksi bangunan, satwa malam

**📊 Data & Peta**
94. Data Storytelling — jurnalisme data, laporan, iklim
95. Projection-Mapped Model — tata kota, data kota
96. Data Physicalization — laporan tahunan, data energi
97. Transit Map — transportasi, pertumbuhan, jaringan
98. 3D Map Explainer — geopolitik, perdagangan, sungai & medan
99. Blob Simulation — seleksi alam, teori permainan, wabah & antrean

✦ = butuh generator gambar (Codex CLI user atau tool gambar lain). Tanpa itu style ini tidak bisa dibuat.
<!-- daftar-style:akhir -->

Setelah user memilih:
- Cocokkan nomor/nama ke folder lewat `$LIB/styles/README.md`. Kalau ragu, tunjukkan 2–3 yang paling mirip dan tanya.
- Baca `$LIB/styles/<slug>/STYLE.md`.
- Style ✦: jalankan `"$LIB/.venv/bin/python" core/image/gen_image.py --check` (dari `$LIB`, setelah deps siap). Kalau gagal, bilang jelas dan tawarkan 2–3 style non-✦ yang mirip. Jangan pernah menggambar karakter di kode sebagai pengganti.
- Konfirmasi singkat: nama style + satu kalimat karakternya. Lanjut ke Tahap 2.

---

## Tahap 2 — Naskah

Tanya dengan AskUserQuestion (header "Naskah"):
1. **Tempel naskah saya** — user menempel naskah narasi di chat (atau upload .txt/.docx/.pdf).
2. **Kasih 5 ide topik** — kamu yang mengusulkan.

**Jika user menempel naskah:** baca, rapikan ejaan hanya kalau user minta, perkirakan durasi (±2,5 kata/detik untuk Bahasa Indonesia), beri tahu kalau lebih dari 3 menit (waktu render & token berlipat). Naskah user tidak diubah isinya.

**Jika minta ide:** tulis **5 ide topik baru** yang cocok dengan karakter style yang dipilih (lihat "uses" di `STYLE.md`). Setiap ide: judul, hook 3 detik pertama, satu kalimat isi, perkiraan durasi. Minta user pilih nomor (teks biasa atau AskUserQuestion dengan 4 opsi + Other). Lalu tulis naskah narasi lengkap (default 45–90 detik, Bahasa Indonesia, hook di 3 detik pertama, satu subjek–satu tujuan–satu belokan, penutup yang menggema; DIRECTOR.md §3). Fakta yang dipakai harus benar — cari dulu bila perlu. Tampilkan naskahnya dan minta oke/revisi sekali.

Simpan naskah final sebagai `<proyek>/script.txt`.

---

## Tahap 3 — Suara (dan format)

Satu panggilan AskUserQuestion berisi dua pertanyaan:

**Suara** (header "Suara"):
1. **ElevenLabs (Recommended)** — suara AI paling natural.
2. **Upload rekaman sendiri** — user merekam naskahnya sendiri (mp3/wav/m4a).

**Format** (header "Format"): 16:9 YouTube (1920×1080) (Recommended) · 9:16 Shorts/Reels/TikTok (1080×1920).

Sertakan juga di pesan yang sama, kalau ada: tool sistem yang belum terpasang (dari Tahap 0), dan untuk style ✦ cara membuat gambarnya.

### A. ElevenLabs
- **Kalau connector ElevenLabs tersedia** (tool `mcp__ElevenLabs__creative_*`, cari dengan ToolSearch):
  1. `creative_list_voices` dengan `languages: ["id"]` (atau bahasa naskah) + kata kunci sesuai mood style (mis. "warm storytelling", "documentary"). Pilih satu suara yang cocok; jangan suruh user memilih dulu.
  2. Jalankan `creative_generate_speech` dengan `estimate_only: true` untuk seluruh naskah, sampaikan biaya kreditnya, tunggu "ya" dari user (memakai kredit).
  3. Generate sekali saja (`generations_count: 1`, model `eleven_multilingual_v2` atau `eleven_v3`/`eleven_v4` bila ingin tag ekspresi). Jangan panggil ulang untuk retry — itu menagih lagi. Pantau dengan `creative_get_flow_run_status`.
  4. Ambil file audionya (`creative_get_generations`). Kalau shell tidak bisa mengunduh URL-nya, berikan link flow ke user dan minta mereka download lalu upload file mp3-nya di chat.
- **Kalau connector tidak ada:** sarankan menghubungkan connector ElevenLabs (SearchMcpRegistry → SuggestConnectors), atau minta user generate sendiri di elevenlabs.io (beri saran: model Multilingual v2, stability ±45%, similarity ±75%, tempel isi `script.txt`) lalu upload mp3-nya.
- Jangan pernah meminta API key di chat.

### B. Rekaman sendiri
Minta user upload file rekamannya. Pastikan naskahnya sudah ada (`script.txt`); kalau user belum menempelkannya, minta **tempel naskah narasi** yang dibacakan, karena analisa mencocokkan audio dengan teks.

### Cadangan
Kalau keduanya tidak bisa (tidak ada kredit, tidak bisa upload), tawarkan TTS gratis edge-tts suara `id-ID-ArdiNeural` / `id-ID-GadisNeural` (butuh internet; kualitas di bawah ElevenLabs).

Simpan audio sebagai `<proyek>/voice/narasi.<ext>`, lalu ubah ke WAV 48 kHz mono: `ffmpeg -i narasi.<ext> -ar 48000 -ac 1 narasi.wav`.

---

## Tahap 4 — Analisa (otomatis, tampilkan ringkas, jangan berhenti)

1. **Transkrip & timing kata** dengan faster-whisper (dari deps voice):
   ```sh
   "$LIB/.venv/bin/python" - "<proyek>/voice/narasi.wav" "<proyek>/voice/words.json" id <<'PY'
   import sys, json
   from faster_whisper import WhisperModel
   wav, out, lang = sys.argv[1:4]
   m = WhisperModel("small", compute_type="int8")
   segs, _ = m.transcribe(wav, language=lang, word_timestamps=True, vad_filter=True)
   words = [{"w": w.word.strip(), "t0": round(w.start, 3), "t1": round(w.end, 3)} for s in segs for w in s.words]
   json.dump(words, open(out, "w"), ensure_ascii=False, indent=1)
   print(len(words), "kata,", words[-1]["t1"] if words else 0, "detik")
   PY
   ```
   (Ganti `id` dengan kode bahasa naskah. Model `small` diunduh sekali, ±480 MB.)
2. **Cocokkan dengan `script.txt`**: tandai kata yang beda/terlewat. Untuk subtitle, pakai ejaan dari naskah dengan timing dari whisper. Kalau ada bagian naskah yang tidak diucapkan atau sebaliknya, beri tahu user dalam satu baris.
3. **Pecah jadi beat/adegan**: kelompokkan per kalimat/jeda (>0,4 s), beri tiap beat waktu mulai–selesai, isi visual, mood, dan titik tekanan (kata kunci, angka) untuk sinkron animasi & SFX.
4. **Ukur audio**: durasi total, loudness (`ffmpeg -af ebur128`), jeda panjang, noise. Rekaman user dipakai apa adanya (boleh dibersihkan ringan: high-pass 80 Hz, kompresi, de-noise ringan); jangan potong isi.
5. Tulis `<proyek>/ANALISA.md` (tabel beat) dan tampilkan ringkasan 5–8 baris ke user: durasi, jumlah adegan, mood, rencana pembuka & penutup. **Lanjut langsung** ke Tahap 5 kecuali user sebelumnya minta storyboard dulu.

Durasi film = durasi narasi + ±1 s pembuka dan ±1,5 s penutup. Semua gambar mengikuti timing narasi, bukan sebaliknya.

---

## Tahap 5 — Generate final.mp4

Ikuti `$LIB/AGENTS.md` (Workflow langkah 2–6), `DIRECTOR.md`, dan `TECHNIQUE.md`, dengan penyesuaian idipmotion:

- **Treatment**: tulis `TREATMENT.md` (3 kandidat struktur + pilihanmu) berdasarkan `ANALISA.md`. Baru setelah itu `sh "$SETUP" demo <slug>` untuk mempelajari teknik demo — jangan meniru cerita/shot demo.
- **Look**: render still contoh dengan kode gambar asli, cek terhadap `STYLE.md`.
- **Suara**: pakai `voice/narasi.wav` (bukan TTS pustaka). Lewati langkah TTS & `asr_check.py` — timing sudah dari `words.json`.
- **Ukuran**: 9:16 → tambahkan `--size 1080x1920` ke semua tool render; tata letak dari `innerWidth × innerHeight`. Frame rate default 24 fps kecuali `STYLE.md` menentukan lain.
- **Subtitle**: dibakar ke gambar sesuai gaya caption style itu, teks dari naskah, timing dari `words.json`; ekspor `subtitles_id.srt`.
- **Musik & SFX**: skor orisinal sesuai palet suara style, duck di bawah narasi (narasi ±10 dB di atas musik), SFX di titik tekanan dari analisa.
- **Mix & master**: `mux.sh` (−14 LUFS). Nama file akhir: **`<proyek>/final.mp4`**, plus `poster.jpg`.
- **Cek sebelum kirim** (DIRECTOR.md §11): contact sheet, cek frame hitam, loudness, subtitle sinkron, tidak ada tanda/kredit LemoLab di film. Satu ronde perbaikan.
- Kalau ada error, baca, perbaiki penyebabnya, ulangi. Kembali ke user hanya untuk keputusan atau sesuatu yang cuma mereka punya.

**Serahkan:** kirim `final.mp4` (dan `poster.jpg`) dengan SendUserFile, sebutkan lokasi folder proyek (`build.sh` untuk render ulang, `TREATMENT.md`, `ANALISA.md`, `subtitles_id.srt`, `CREDITS`). Ingatkan satu kalimat: `CREDITS` berisi aset pihak ketiga & lisensinya, dan user bertanggung jawab atas materi yang mereka pakai.

Laporan progres singkat dalam bahasa user; pakai task list untuk tahap 4–5.
