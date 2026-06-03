# Membuat Claude Code Memverifikasi Hasil Kerjanya Sendiri

> Tutorial lengkap — encode manual check kamu sebagai skill agar AI bekerja mandiri
>
> Sumber: Video ClaudeDevs — "How do you get Claude Code to check its own work before handing it back?"

---

## Daftar Isi

1. [Masalah: Turn-Based Loop yang Bikin Boros Token](#1-masalah)
2. [Solusi: Verification Loop Otomatis](#2-solusi)
3. [Langkah 1: Petakan Manual Check Kamu](#3-langkah-1)
4. [Langkah 2: Kenali Tools yang Bisa Claude Drive](#4-langkah-2)
5. [Langkah 3: Encode Sebagai Skill](#5-langkah-3)
6. [Demo: Like Button yang Ngeces Layout Shift](#6-demo)
7. [Layer Kedua: Code Review oleh Agent Lain](#7-layer-kedua)
8. [Orkestrasi: Satu Skill untuk Semua](#8-orkestrasi)
9. [Kesimpulan](#9-kesimpulan)

---

## 1. Masalah: Turn-Based Loop yang Bikin Boros Token

Kebanyakan sesi AI coding berjalan seperti ini:

1. Kamu minta perubahan
2. Agent baca konteks, action, dan ngasih response
3. Kamu cek hasilnya, minta perubahan lagi
4. Ulang terus

Ini seperti **turn-based game** — setiap turn nunggu kamu. Kadang harus bolak-balik berkali-kali sampai hasilnya sesuai.

> *"Like humans, agents produce better work when they receive feedback. But the feedback doesn't always have to come from you."*

Masalah utamanya: **manual verification steps** kamu biasanya **tidak ada di codebase**. Claude nggak bisa tahu langkah-langkah yang kamu lakukan buat ngecek fitur — ngecek console, klik tombol, verify response endpoint.

---

## 2. Solusi: Verification Loop Otomatis

Sebagian feedback sebenarnya bisa datang dari tools yang **deterministic**: type checker, test suite, runtime errors. Itu sudah jalan — kode lolos atau nggak.

Tapi yang **nggak bisa di-infer** oleh Claude adalah **langkah manual** yang kamu lakukan — ngecek tampilan, buka browser, verify flow.

Solution: **encode verification steps sebagai skill.** Semakin banyak yang kamu encode, semakin dekat first response Claude dengan yang kamu mau.

> *"The closer the first response will land to what you had in mind. You will spend less time babysitting, fewer tokens on back and forth, and free yourself up to work on something else while code iterates."*

---

## 3. Langkah 1: Petakan Manual Check Kamu

Tulis **best practices version** dari apa yang selama ini kamu lakukan manual:

### Web / Frontend
```
✅ Run dev server
✅ Open browser ke halaman yang relevan
✅ Klik-klik sebagai user
✅ Check console buat error
✅ Ambil screenshot
✅ Cek Web Vitals (CLS, LCP, FID)
```

### Backend / API
```
✅ Hit endpoint
✅ Check status code
✅ Validasi response body
✅ Check database state (kalau perlu)
```

### Mobile / Desktop
```
✅ Buka simulator (iOS/Android)
✅ Navigate sesuai flow
✅ Screenshot tiap state
✅ Check output log
```

> *"Whatever your manual check looks like, there's usually a way to hand it off to Claude."*

---

## 4. Langkah 2: Kenali Tools yang Bisa Claude Drive

Ini yang bikin semuanya mungkin — Claude bisa mengoperasikan tools ini sendiri:

| Domain | Tool | Kemampuan |
|--------|------|-----------|
| Frontend | **Claude Code Chrome Extension** | Navigasi, klik, screenshot |
| Frontend | **Desktop Preview** | Preview lokal |
| Frontend | **Chrome DevTools MCP** | Baca console, ambil performance trace, Web Vitals |
| Backend | **HTTP request via Bash** | Hit endpoint, baca response |
| Mobile | **iOS Simulator MCP** | Buka app, screenshot |
| Mobile | **Android Simulator MCP** | Navigasi, inspect |
| Desktop | **Computer Use** | Operasikan GUI secara umum |

---

## 5. Langkah 3: Encode Sebagai Skill

Setelah workflow kamu petakan, waktunya diencode sebagai **Claude Code Skill**.

Caranya:
1. Panggil **skill creator** di Claude Code
2. Minta Claude interview kamu tentang workflow yang biasa dilakukan
3. Kalau buntu, minta Claude bantu — *"help with domain best practices"* dan minta ditunjukin *"what an end-to-end verification skill might look like"*

Contoh skill yang dihasilkan dari workflow frontend:

```
Skill: verify-ui-change
- Buka dev server (npm run dev)
- Navigate ke halaman yang berubah
- Screenshot before
- Klik tombol/elemen sesuai perubahan
- Screenshot after
- Baca console errors via DevTools MCP
- Capture performance trace (Web Vitals)
- Report: apa yang berfungsi, apa yang bermasalah
```

---

## 6. Demo: Like Button yang Ngeces Layout Shift

Dalam video, demo dimulai dari halaman yang **memang sudah ada layout shift** — masalah yang belum diperbaiki.

Claude diminta: **"Add a like button"** — tugas yang sama sekali tidak terkait dengan layout shift.

Yang terjadi:
1. Claude tambah like button
2. Karena ini perubahan UI, skill verifikasi otomatis jalan
3. Dev server start, preview terbuka
4. Klik like button — confirm berfungsi ✅
5. Ambil screenshot
6. Skill juga nyuruh capture **performance trace via Chrome DevTools MCP**
7. Claude report balik:

> *"The like button works but there's layout shift on this page."*

**Layout shift ketahuan** — padahal bukan bagian dari task. Skill-lah yang menangkapnya karena *"checking Core Web Vitals is part of the workflow we created."*

> Ini contoh kecil — semakin banyak workflow di-encode, semakin luas coverage verifikasi otomatis.

---

## 7. Layer Kedua: Code Review oleh Agent Lain

Sebelum ship ke production, perlu **second pair of eyes** — atau *another agent*.

Seorang **second agent** beda dari agent yang nulis kode:
- Nggak punya **bias** yang sama
- Punya konteks sendiri
- Nggak terpengaruh percakapan sebelumnya
- Review jadi lebih **honest**

### Opsi Code Review

| Opsi | Cara Kerja |
|------|------------|
| **Code Review Plugin** | Spin up beberapa sub-agent paralel — masing-masing lihat perubahan dari angle berbeda, kumpulin findings, post hasil ke PR |
| **Managed Code Review** | Fitur built-in Claude Code — auto-run tiap PR via GitHub (Team & Enterprise plans) |

> *"Which ever you pick, it's helpful to have a last line of defense before merging.""

---

## 8. Orkestrasi: Satu Skill untuk Semua

Sekarang kamu punya dua layer:

```
Layer 1: Verification — jalan saat Claude ngerjain fitur
Layer 2: Review — jalan sebelum merge, dari agent yang nulis kode
```

Tapi alurnya masih terpisah:

```
Kamu bikin perubahan → cleanup → verify → commit → buka PR → review → pantau CI
```

Bisa di-roll jadi **satu workflow** dengan bikin **skill yang manggil skill lain.**

### Contoh: Shipping Skill Tim Claude Code

Tim Claude Code punya satu skill yang mereka jalankan tiap mau shipping fitur:

1. **Build clean-up skill** — bersihin disk, hapus file sampah
2. **Custom verify skills** — confirm perubahan works end-to-end
3. **Design check** — jalan otomatis kalau diff nyentuh UI
4. **Buka PR** — dan subscribe
5. **Pantau CI** — fix failure yang muncul otomatis

---

## 9. Kesimpulan

Inti dari video ini:

| Sebelum | Sesudah |
|---------|---------|
| Kamu verify manual tiap perubahan | Claude verify sendiri pakai skill |
| Bolak-balik feedback 3-5x | First response lebih akurat |
| Buka browser, klik manual, cek console | Semua otomatis via MCP tools |
| Code review terpisah, sering skipped | Sub-agent review tiap PR |
| Workflow tercecer di kepala | Workflow ter-encode sebagai skill |

> *"Your workflows might look different. The point is to hand off as much as possible so Claude can verify its own work end to end."*

### Action Items

Jika kamu mau mulai sekarang:

- [ ] Catat 3-5 langkah manual yang selalu kamu lakukan saat ngecek fitur
- [ ] Identifikasi tools yang bisa Claude drive buat langkah tersebut
- [ ] Pakai **skill creator** Claude Code untuk encode workflow pertama
- [ ] Setup **code review plugin** atau **managed review** untuk layer kedua
- [ ] Gabungin semua jadi **satu skill orkestrasi**

---

*Artikel ini dibuat berdasarkan video tutorial dari [@ClaudeDevs](https://x.com/ClaudeDevs/status/2061900434722496604). Screenshot diambil langsung dari video menggunakan yt-dlp + ffmpeg.*
