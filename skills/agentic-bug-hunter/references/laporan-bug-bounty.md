# Cara bikin laporan Bug Bounty yang benar

Panduan ini dibagikan Andra pada 2026-11-19. Tujuannya: laporan cepat di-triage dan bounty lebih layak. Laporan jelas plus bukti kuat plus dampak nyata sama dengan triage lebih cepat dan peluang bounty lebih besar.

## Sebelum menulis: cek dan lakukan ini

- Baca scope dan aturan program, pastikan bug in-scope.
- Cek duplikat di disclosed reports dan changelog.
- Uji aman: pakai akun sendiri, jangan sentuh data user lain, hindari DoS.
- Verifikasi ulang, jangan sampai false positive.

## Struktur laporan

### 1. Judul

Spesifik: jenis bug plus lokasi plus dampak.

- Salah: "XSS di website"
- Benar: "Stored XSS di kolom komentar /posts/{id} memungkinkan pengambilalihan sesi"

### 2. Ringkasan

2-3 kalimat. Apa bug-nya, di mana, akibatnya.

### 3. Severity

Usulkan Low, Medium, High, atau Critical. Idealnya pakai CVSS plus alasan. Jangan dilebih-lebihkan, karena kredibilitas taruhannya.

### 4. Langkah reproduksi

Ini bagian paling penting. Harus bisa diikuti orang asing dari nol. Cantumkan URL, parameter, metode HTTP, akun atau role, payload atau request lengkap, plus browser dan versinya.

### 5. Proof of Concept

Screenshot, video singkat, atau skrip minimal. Samarkan data sensitif. Buktikan dampak tanpa merusak.

### 6. Dampak

Skenario realistis saja. Siapa terdampak, data apa yang bisa diakses, apa yang bisa dilakukan penyerang. Jangan berspekulasi liar.

### 7. Rekomendasi perbaikan

Berikan saran singkat: validasi input, output encoding, cek otorisasi di server, rate limiting. Opsional, tapi biasanya disukai tim.

### 8. Info tambahan

Lingkungan uji, tanggal dan waktu, referensi CWE dan OWASP.

## Tips biar diterima

- Satu laporan sama dengan satu bug, kecuali chain dan jelaskan rantainya.
- Bahasa profesional dan netral, jangan menuntut atau menyebut bounty di awal.
- Fokus dampak bisnis: account takeover, data leak, RCE biasanya dinilai tinggi.
- Selalu ada bukti yang bisa diulang.
- Berhenti setelah bukti cukup, jangan exploit lebih jauh.
- Balas klarifikasi cepat dan sopan.
- Patuhi disclosure policy, jangan publikasi sebelum diizinkan.

## Kesalahan umum yang sering terjadi

- Judul terlalu umum.
- Langkah reproduksi ambigu.
- Lapor hasil scanner tanpa verifikasi.
- Severity dilebih-lebihkan.
- Lapor out-of-scope atau known issue.
- Spam laporan duplikat atau berkualitas rendah.

## Template ringkas

Judul: [Bug] pada [komponen] memungkinkan [dampak]

Ringkasan, Severity (CVSS), Langkah Reproduksi, PoC, Dampak, Rekomendasi, Lingkungan.
