# Catatan Les: panduan GitHub Pages

Isi folder ini:
- `index.html`: tampilan webnya
- `data.json`: semua data murid, kehadiran, dan pembayaran

## 1. Pasang di GitHub (sekali saja)

1. Buat akun di github.com, lalu klik **New repository**.
2. Isi nama, misalnya `catatan-les`, pilih **Public**, lalu **Create repository**.
3. Klik **uploading an existing file**, tarik `index.html` dan `data.json`, lalu **Commit changes**.
4. Buka **Settings → Pages**. Di bagian **Branch** pilih `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Linknya muncul di halaman itu, bentuknya `https://namakamu.github.io/catatan-les/`. Itulah link yang dibagikan ke orang tua.

## 2. Aktifkan mode edit (sekali per perangkat)

Orang tua hanya bisa melihat. Kamu bisa mengedit setelah memasukkan token GitHub di perangkatmu.

**Buat token:**
1. Di GitHub buka **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Isi nama, misalnya `catatan-les`, dan pilih masa berlaku (misalnya 1 tahun).
3. **Repository access**: pilih **Only select repositories**, lalu pilih repo `catatan-les`.
4. **Permissions → Repository permissions → Contents**: ubah ke **Read and write**.
5. Klik **Generate token**, lalu salin tokennya (diawali `github_pat_`). Token hanya tampil sekali.

**Masuk di webnya:**
1. Buka link webmu, klik **Hanya lihat · Masuk** (di HP: tombol **Masuk edit** di kanan atas).
2. Isi repository (`namakamu/catatan-les`), branch (`main`), dan tempel token. Klik **Masuk**.
3. Lencana berubah jadi **Mode edit**. Ulangi langkah ini di perangkat lain yang mau dipakai mengedit.

**Cara kerja:** setiap centang atau perubahan disimpan otomatis sebagai commit ke `data.json` (muncul tulisan "Tersimpan ke GitHub"). Tampilan orang tua ikut berubah 1 sampai 2 menit kemudian, karena GitHub perlu membangun ulang halamannya. Riwayat commit juga jadi cadangan, jadi kalau salah, data lama bisa dikembalikan.

## 3. Yang bisa kamu edit di webnya

- Centang kehadiran di Kalender, Database, atau halaman murid
- Tandai lunas, ganti nama, tarif, dan catatan murid
- Tambah murid, arsipkan murid yang berhenti les, atau hapus total
- Ganti nama halaman di Beranda (bagian Pengaturan)

Kalau mau, `data.json` tetap bisa diedit manual lewat GitHub. Format satu murid:

```
{"id": "s1", "nama": "Murid 1", "tarif": 50000, "catatan": "", "aktif": true,
 "hadir": ["2026-11-03", "2026-11-05"], "lunas": ["2026-10"]}
```

Kalau webnya menampilkan "Data belum bisa dimuat", biasanya ada koma atau tanda kutip yang kurang di `data.json`.

## 4. Kirim rekap ke orang tua

Buka nama murid, pilih **Hari**, **Minggu**, atau **Bulan** di bagian *Rekap untuk orang tua*, tekan **Unduh gambar**, lalu kirim lewat WhatsApp.

## Keamanan dan privasi

- Token hanya tersimpan di browser perangkatmu dan tidak masuk ke repository. Jangan dibagikan, dan jangan dipakai di komputer bersama.
- Token hanya bisa mengubah isi repo itu. Kalau token bocor, hapus di **Settings → Developer settings → Fine-grained tokens**.
- Repository Public berarti siapa pun yang tahu linknya bisa membaca `data.json` dan melihat semua nama murid beserta kehadirannya. Pertimbangkan memakai nama panggilan atau inisial, dan jangan menaruh nomor telepon di `catatan`.
