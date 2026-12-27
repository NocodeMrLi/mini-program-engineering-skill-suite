<p align="center">
  <img src="assets/readme-cover.webp?v=3.9.0" alt="Mini Program Engineering Skill Suite cover" width="100%">
</p>

# Mini Program Engineering Skill Suite

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
  <img src="https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/actions/workflows/ci.yml/badge.svg" alt="CI">
  <img src="https://img.shields.io/badge/platform-WeChat%20%7C%20Alipay%20%7C%20Douyin-07C160.svg" alt="Platform: WeChat | Alipay | Douyin">
  <img src="https://img.shields.io/badge/type-Agent%20Skill%20Suite-7B61FF.svg" alt="Type: Agent Skill Suite">
  <img src="https://img.shields.io/badge/category-Evidence--First%20Engineering-FF6B35.svg" alt="Category: Evidence-First Engineering">
  <img src="https://img.shields.io/badge/stack-Taro%20%7C%20uni--app%20%7C%20native-4CAF50.svg" alt="Stack: Taro / uni-app / native">
  <img src="https://img.shields.io/badge/runtime-Python%203.9%2B-3776AB.svg" alt="Runtime: Python 3.9+">
  <img src="https://img.shields.io/badge/lang-Bahasa%20Indonesia-16A34A.svg" alt="Language: Bahasa Indonesia">
  <img src="https://img.shields.io/badge/status-Active%20Development-22C55E.svg" alt="Status: Active Development">
  <img src="https://img.shields.io/badge/version-3.9.0-0EA5E9.svg" alt="Version: 3.9.0">
</p>

<p align="center">
  <a href="./README.md">中文</a> ·
  <a href="./README.zh-Hant.md">繁體中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.th.md">ไทย</a> ·
  <a href="./README.id.md">Bahasa Indonesia</a>
</p>

**Mini Program Engineering Skill Suite** adalah kumpulan Agent Skill untuk membantu pengembangan WeChat Mini Program dari nol, mengambil alih proyek yang sudah ada, dan menyiapkan rilis dengan bukti yang jelas. Suite ini memecah pekerjaan menjadi alur yang dapat dieksekusi: apa yang harus dikonfirmasi, bagaimana membangunnya, sejauh mana pekerjaan sudah selesai, dan bukti apa yang tersedia.

Nama Tionghoa: **小程序开发工程技能套件**.

3.6.0 memperkuat tiga keputusan: membedakan keterlambatan pembaruan dari ketidaksesuaian nyata; memeriksa identitas, lingkungan dan cakupan lengkap bersama status; serta menyelaraskan pratinjau tindakan destruktif, konfirmasi dan eksekusi. Alur produk tetap dipertahankan, input disimpan saat gagal, hasil yang belum pasti diperiksa sebelum mencoba lagi, dan tindakan pengguna maupun tes tanpa perubahan tidak diulang tanpa alasan.

> Catatan: lapisan fakta platform kini mencakup WeChat, Alipay, dan Douyin (kemampuan deteksi dilabeli jujur — lihat "Kesegaran Aturan Platform" di bawah). Untuk LINE MINI App, Telegram Mini Apps, atau ekosistem mini app lain, prinsip suite ini dapat dijadikan referensi, tetapi aturan platform tetap perlu diadaptasi secara terpisah.

3.7.0 memperkuat dua alur yang sudah ada: [umpan balik berkelanjutan](skills/mini-program-project-intake-skill/references/intake-workflow.md) mempertahankan konfirmasi lama dan hal baru yang belum diketahui per subitem sesuai cakupan yang disepakati; [pemulihan formulir](skills/mini-program-ui-device-skill/references/ui-device-workflow.md) memeriksa lokasi kesalahan, koreksi, dan input yang tersimpan. Verifikasi UI dan perilaku perangkat di proyek tujuan.

3.8.0 melindungi kolom yang tidak diedit saat pembacaan awal rekaman lama masih berjalan, sesuai kontrak penulisan penuh atau pembaruan parsial yang aman. Pemetaan galat server yang aman mencegah nilai autentikasi akhir masuk ke respons klien, log, dan halaman. Hanya berlaku pada alur edit asinkron atau autentikasi rahasia terkait, tanpa menambah penantian, konfirmasi, atau panggilan eksternal pada alur normal.

3.9.0 membedakan rentang riwayat daring yang diizinkan dari masa penyimpanan salinan luring dan memeriksa kesalahan hitung setelah versi lama menulis ulang data. Jika penghapusan massal mengizinkan pelompatan atau pemrosesan ulang, uji bahwa perubahan terkait membatalkan konfirmasi lama meski item pertama dilewati atau hasil lama digunakan kembali.

---

## Sorotan Utama

- **Lapisan fakta tiga platform**: satu sumber kebenaran aturan platform WeChat / Alipay / Douyin, dengan capability doctor yang mendeteksi stack dan platform target secara otomatis. Kemampuan deteksi dilabeli jujur: WeChat mendukung pemantauan fingerprint deterministik, sementara Alipay / Douyin mengandalkan pemeriksaan dokumen resmi saat runtime dan laporan pengguna, bukan berpura-pura deteksi otomatis (lihat [Kesegaran Aturan Platform](#kesegaran-aturan-platform)).
- **Pipeline kesegaran aturan platform**: eksekusi memeriksa dokumen resmi terkini, sementara lapisan konten memeriksa drift setiap minggu. Hanya pembaruan `facts.md` yang konsisten menurut audit dibuatkan PR dengan auto-merge setelah CI lulus; hasil lain tetap menjadi issue (lihat [Kesegaran Aturan Platform](#kesegaran-aturan-platform)).
- **Sesi Agent nyata dan verifikasi artefak**: tier1 adalah pemeriksaan statis lokal; tier2/3 dan penilaian independen memakai sesi Agent nyata, sementara rilis perubahan perilaku memerlukan tier4 proyek anonim berpasangan. 3.6.0 telah menyelesaikan evaluasi berlapis dengan ZCode / GLM, memakai GLM-5.3-Flash untuk perbandingan artefak dan penilaian kualitas independen akhir. Model, cakupan dan bukti tercatat di [EVALUATIONS.md](EVALUATIONS.md).
- **Pemeriksaan operasi sehari-hari lebih lengkap**: memandu Agent memeriksa penyegaran saat kembali, penutupan dan pembukaan dialog, pengetikan lanjutan dengan autosave, serta pemulihan kegagalan cloud agar status lama tidak mengganggu pekerjaan baru. Hasil harus diverifikasi pada proyek tujuan.
- **Kualitas utama, kemajuan terlihat**: lanjutkan alur utama, berikan hasil yang dapat diperiksa, uji ulang sesuai perubahan, kegagalan nyata atau kekurangan bukti, dan segera serahkan langkah manual pilihan pengguna agar konfirmasi dan koordinasi tidak berulang.
- **Disiplin rekayasa berbasis bukti**: setiap klaim status harus didukung bukti yang cocok, jika tidak maka dilabeli unknown secara jujur. Disiplin ini dirapikan menjadi lapisan skill fondasi `foundation/` yang netral domain dan dapat digunakan ulang oleh suite rekayasa Agent mana pun (lihat [Prinsip Desain](#prinsip-desain)).
- **Evaluasi berlapis + penandatanganan independen**: tier1 struktur / tier2 routing / tier3 perilaku / tier4 non-regresi artefak proyek sintetis anonim, penilaian independen with-skill vs. baseline, dan batch held-out yang tetap dibekukan hingga rilis — semua gerbang harus PASS sebelum rilis (lihat [EVALUATIONS.md](EVALUATIONS.md)).
- **Tata kelola rilis kelas supply chain**: SHA256 + dual manifest + packaging fail-closed + verifikasi ulang sisi penerima + pemindaian informasi sensitif tanpa temuan; konsistensi struktur README enam bahasa dijaga oleh skrip (lihat [Integritas Paket](#integritas-paket)).

---

## Pahami Skill Ini dalam 32 Detik

Jika Anda ingin melihat gambaran singkat tentang masalah yang diselesaikan, asal-usulnya, dan cara penggunaannya, mulai dari [video penjelasan 32 detik](https://raw.githubusercontent.com/NocodeMrLi/mini-program-engineering-skill-suite/main/assets/readme-promo.mp4) ini.

https://github.com/user-attachments/assets/d382951e-5175-48be-b0c0-44ba210706f1

<sub>Video ini hanya menjelaskan posisi suite, asal-usul, dan batas penggunaannya.</sub>

---

## Status Proyek

Repository ini adalah halaman publik untuk suite ini dan dirilis dengan **MIT License**. Siapa pun dapat melihat, menggunakan, mengubah, dan mendistribusikannya kembali. Lihat [LICENSE](LICENSE) untuk detailnya.

---

## Masalah yang Diselesaikan

Bagi orang yang belum pernah mengirimkan mini program, tantangan utamanya bukan hanya menulis kode. Yang sulit adalah mengetahui apa yang perlu dikonfirmasi terlebih dahulu, keputusan mana yang berdampak ke tahap berikutnya, kapan harus berhenti untuk memverifikasi, dan langkah rilis mana yang tidak boleh dilewati berdasarkan asumsi.

Masalah umum:

- environment dan konfigurasi tidak konsisten；
- permission atau privacy policy baru diketahui kurang setelah siap rilis；
- UI terlihat benar di simulator tetapi rusak di perangkat nyata；
- build, submission, acceptance, dan release tercampur；
- perubahan yang belum disetujui terdorong ke online dan perlu rollback cepat.

Suite ini membantu Agent mengubah risiko tersebut menjadi alur engineering: memahami tujuan dan batas, membuat spesifikasi dan rencana, melakukan perubahan kecil, memverifikasi bertingkat, lalu menutup risiko rilis. Suite ini tidak menggantikan keputusan bisnis atau produk, tetapi membantu pengguna tahu langkah berikutnya, alasan langkah itu diperlukan, dan bukti apa yang cukup.

---

## Asal dari Proyek Nyata: WordPet

Skill ini tidak ditulis dari tutorial abstrak. Ia disarikan dari kolaborasi jangka panjang pada WeChat Mini Program nyata bernama **WordPet**. Yang dipublikasikan di sini adalah metode engineering yang dapat digunakan ulang: pemecahan produk, implementasi bertahap, verifikasi, acceptance, kesiapan rilis, dan manajemen bukti.

<p align="center">
  <img src="assets/wordpet-origin-case.png" alt="WordPet real project origin case" width="100%">
</p>

<sub>WordPet ditampilkan hanya sebagai contoh asal-usul metode. Repository ini tidak menyertakan source code aplikasi, AppID, cloud resources, konfigurasi privat, data bisnis, status review, atau catatan pengembangan internal. Kode QR hanya disediakan untuk mencoba contoh nyata, dan hasil pemindaian bergantung pada status platform WeChat saat ini.</sub>

---

## Yang Dibantu untuk Agent

- **Mengambil alih proyek**: memahami status sebelum mengubah apa pun；
- **Memperjelas kebutuhan**: mengubah ide kabur menjadi spesifikasi yang dapat diterima；
- **Mencatat keputusan**: menurunkan keputusan produk ke architecture, data, API, permission, dan fallback；
- **Mengubah kode dengan aman**: perubahan kecil, terukur, dan dapat di-rollback；
- **Verifikasi bertahap**: membedakan UI preview, konfirmasi pengguna, integrasi, perangkat, dan final acceptance；
- **Debug berbasis bukti**: mencari masalah dari evidence, bukan dugaan；
- **Melapor dengan jujur**: hanya menyatakan apa yang benar-benar sudah diverifikasi.

---

## Peta Kemampuan

| Area | Tujuan |
| --- | --- |
| Project intake | Read-only discovery, fact map, risk map, dan change boundary |
| Product specification | MVP scope, user flow, state matrix, acceptance criteria |
| Architecture | Module, data, API, permission, dan failure strategy |
| Platform adaptation | Tooling WeChat Mini Program, privacy, permission, dan platform evidence |
| Implementation | Perubahan kecil dengan test dan perlindungan pekerjaan yang sudah diterima |
| UI and device adaptation | Preview-first, responsive, dan pengecekan multi-perangkat |
| Debugging | Reproduction, competing hypotheses, root cause, dan regression coverage |
| Verification | Evidence tiers untuk static, unit, integration, simulator, device, cloud, dan release |
| Release readiness | Version, build, security, privacy, rollback, upload / review / release governance |

---

## Prinsip Desain

- Fakta sebelum tindakan: jangan mengubah proyek lama sebelum statusnya jelas.
- Status mengikuti bukti: hanya laporkan hal yang sudah diverifikasi.
- Tahap tidak boleh dicampur: preview, implementation, build, upload, review, acceptance, dan release adalah tahap berbeda.
- External action perlu izin terpisah: cloud change, upload, submit review, dan publish harus disetujui satu per satu.
- Informasi privat dipisahkan: public package dan README assets harus melewati sensitive-content scan.

---

## Kesegaran Aturan Platform

Aturan platform terus berubah, sehingga aturan yang di-hardcode ke dalam skill pasti kedaluwarsa. Suite ini memakai "segar saat eksekusi, evolusi terkontrol":

- **Periksa bukti resmi sebelum eksekusi.** Untuk upload, pengajuan review, rilis, deklarasi privasi dan kuota, agent harus memeriksa tanggal, sumber serta cakupan fakta dan membaca dokumentasi resmi terkini untuk informasi lama atau berisiko tinggi. Jika tidak dapat dipastikan, pertahankan unknown dan hentikan tindakan yang bergantung padanya. Proses ini tidak menjamin ketepatan versi lama; perbarui suite lokal juga.
- **Konten berevolusi terkontrol.** Pemelihara mendeteksi perubahan aturan dengan alat drift (perbandingan sidik jari halaman resmi) dan mengirimkan pembaruan melalui audit independen beberapa putaran; Anda dapat melaporkan perubahan yang Anda temukan lewat templat **Platform rule drift** di Issues.
- **Ingin versi terbaru?** Unduh paket baru dari Releases dan instal ulang dengan `install.sh --force`; suite tidak pernah memperbarui instalasi lokal secara diam-diam.

Fakta platform dan peta aturan berada di direktori `platforms/`, kini mencakup WeChat, Alipay, dan Douyin. WeChat mendukung pemantauan fingerprint deterministik dengan deteksi drift otomatis mingguan; pusat dokumen Alipay dan Douyin bersifat client-rendered sehingga fingerprint tidak dapat mengamati perubahan konten dan keduanya dilabeli jujur sebagai `manual-only` — kesegaran bergantung pada pemeriksaan dokumen resmi saat runtime dan laporan pengguna, bukan berpura-pura deteksi otomatis. Platform di luar cakupan selalu diperiksa ke sumber resmi dan dibiarkan `unknown`, tidak pernah ditebak.

Lihat [fakta platform WeChat](platforms/wechat/facts.md) untuk ringkasan aturan, tanggal verifikasi, dan sumber resmi yang tercatat. Periksa dokumentasi resmi terkini sebelum melakukan operasi platform.

---

## Cara Menggunakan

Clone repository ini ke direktori skill atau rules pada aplikasi Agent yang mendukung `SKILL.md`. Jika tidak ingin menjalankan perintah sendiri, kirim kalimat berikut ke Agent yang Anda gunakan:

```text
https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git bantu saya menginstal skill ini
```

Untuk Codex App / Codex local skills:

```bash
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git \
  ~/.codex/skills/mini-program-engineering-suite
```

Untuk universal Agent Skills runners:

```bash
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git \
  ~/.agents/skills/mini-program-engineering-suite
```

Jika memakai installer, `--target codex` mengarah ke `~/.codex/skills`, sedangkan `--target agents` mengarah ke `~/.agents/skills`.

Setelah instalasi, buka sesi Agent baru dan jalankan:

```text
/mini-program-engineering-suite Saya ingin membuat WeChat Mini Program dari nol. Bantu mulai dari scope produk dan langkah pengembangan.
```

### Memperbarui Instalasi Yang Ada

Merge repository atau penerbitan tag tidak mengganti file skill lokal. Unduh dan verifikasi paket publik dari Releases, lalu jalankan di direktori hasil ekstraksi:

```bash
cd mini-program-engineering-suite-v3.9.0
bash install.sh --target auto --force
```

Installer terlebih dahulu memindahkan direktori lama ke backup bertimestamp di sampingnya. Gunakan path backup yang ditampilkan pada instalasi ini untuk memindahkannya ke luar direktori penemuan skill. Periksa VERSION pada setiap lokasi instalasi. Jika komponen dipasang terpisah, perbarui salinan atau pintu masuknya agar tidak mencampur versi. Konten baru dapat dibaca pada giliran berikutnya atau sesi baru.

---

## Yang Tidak Dilakukan

Suite ini tidak otomatis menginstal dependency, membuat cloud resources, mengunggah package, mengirim review, merilis versi, atau mengubah status online. Setiap external write action tetap membutuhkan otorisasi terpisah.

---

## Verifikasi

Sebelum dianggap siap dibekukan, suite ini melewati structural validation, sensitive-content scanning, deterministic public-package export, manifest verification, routing evaluation, behavior evaluation, dan independent final judgment.

Periksa fakta platform berdasarkan tanggal, sumber dan cakupan. Jika tidak dapat dipastikan, pertahankan unknown dan hentikan tindakan terkait. Dukungan engine dan cakupan yang benar-benar diuji dicatat terpisah dalam [EVALUATIONS.md](EVALUATIONS.md).

Lapisan evaluasi, batas bukti, dan ringkasan publik per versi dijelaskan di [EVALUATIONS.md](EVALUATIONS.md).

Pemeriksaan lokal:

```bash
python3 -m unittest discover -s tests -q
python3 scripts/validate_suite.py .
python3 scripts/check_i18n_readme_structure.py .
python3 scripts/scan_sensitive_content.py . --format json
```

---

## Integritas Paket

Utamakan package berversi dari [GitHub Releases](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases). Setiap Release menyertakan archive, `package-manifest.json`, `gate-summary.json`, dan `SHA256SUMS` yang mencakup ketiganya. Immutable Releases telah diaktifkan: seluruh asset dilampirkan saat draft dan tag maupun asset tidak dapat diganti setelah publikasi. Hasil gate SemVer dan evaluasi bertanda tangan dapat dibaca dari `gate-summary.json`. Di Linux / GitHub Actions gunakan `sha256sum -c SHA256SUMS`; di macOS gunakan `shasum -a 256 -c SHA256SUMS`. Setelah diekstrak, verifikasi ulang manifest dengan `verify_public_package.py` di dalam package.

Untuk memeriksa package yang diterima:

```bash
python3 <package-dir>/scripts/verify_public_package.py <package-dir>
```

Contoh v3.9.0 (setelah mengunduh dari Release):

```bash
tar -xzf mini-program-engineering-suite-v3.9.0.tar.gz
python3 mini-program-engineering-suite-v3.9.0/scripts/verify_public_package.py \
  mini-program-engineering-suite-v3.9.0
```

---

## Versi

3.6.0 memperkuat rekonsiliasi lintas waktu, pemeriksaan status dan identitas secara terpisah, serta pengikatan cakupan pratinjau tindakan destruktif dengan penulisan atomik. Alur kerja lama dipertahankan tanpa konfirmasi, unggahan atau tes ulang yang tidak perlu. Untuk cakupan evaluasi GLM dan hasil rilis aktual, lihat [EVALUATIONS.md](EVALUATIONS.md) dan Release.

Versi saat ini: **3.9.0**. Lihat [paket publik dan status rilis](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.9.0), [CHANGELOG.md](CHANGELOG.md) untuk riwayat, serta [EVALUATIONS.md](EVALUATIONS.md) untuk cakupan evaluasi dan batas bukti.

Verifikasi rilis v3.6.0 lulus 386/386 tes deterministik, 9/9 pemeriksaan CI pada commit akhir yang ditandatangani dan 12/12 skenario teknis serta kolaborasi. Dua kasus dengan delapan laporan akhir menghasilkan kenaikan skor artefak rata-rata 2.7375, tanpa kesalahan kritis kandidat atau penurunan dimensi penting. Dua penilaian kualitas independen akhir dan verifikasi tanda tangan RSA tepercaya juga lulus. Checksum keempat aset rilis dan seluruh 129 file publik sama persis per byte dengan ekspor tag. Pemeriksaan ini tidak menggantikan penerimaan perangkat nyata, cloud atau transaksi nyata pada proyek tujuan, dan tidak mengukur peningkatan kecepatan rekayasa.

---

## Lisensi

Lisensi: **MIT License**.
