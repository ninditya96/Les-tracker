# Catatan Les: panduan GitHub Pages

Isi folder ini:
- `index.html`: tampilan webnya (jangan diubah kalau tidak perlu)
- `data.json`: semua data murid, kehadiran, dan pembayaran (ini yang kamu edit)

## 1. Pasang di GitHub (sekali saja)

1. Buat akun di github.com, lalu klik **New repository**.
2. Isi nama, misalnya `catatan-les`, pilih **Public**, lalu **Create repository**.
3. Klik **uploading an existing file**, tarik `index.html` dan `data.json`, lalu **Commit changes**.
4. Buka **Settings → Pages**. Di bagian **Branch** pilih `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Linknya muncul di halaman itu, bentuknya `https://namakamu.github.io/catatan-les/`. Itulah link yang dibagikan.

## 2. Cara mengedit data

Buka `data.json` di GitHub, klik ikon pensil, ubah, lalu klik **Commit changes**. Webnya ikut berubah dalam 1 sampai 2 menit (muat ulang halamannya).

Contoh satu murid:

```
{"id": "s1", "nama": "Murid 1", "tarif": 50000, "catatan": "", "aktif": true,
 "hadir": ["2026-11-03", "2026-11-05"], "lunas": ["2026-10"]}
```

| Mau apa | Caranya |
|---|---|
| Catat anak ikut les | Tambah tanggalnya di `hadir`, format `"2026-11-12"`, dipisah koma |
| Tandai bulan sudah lunas | Tambah bulannya di `lunas`, format `"2026-11"` |
| Ganti nama atau tarif | Ubah `nama` atau `tarif` (angka saja, tanpa titik) |
| Murid berhenti les | Ubah `"aktif": true` menjadi `"aktif": false`. Riwayat lamanya tetap ada |
| Tambah murid baru | Salin satu baris murid, beri `id` baru yang belum dipakai (misalnya `s14`), lalu ubah isinya |
| Hapus murid total | Hapus seluruh baris murid itu |
| Ganti nama halaman | Ubah `judul` di baris paling atas |

Hal yang sering salah:
- Setiap baris murid diakhiri koma, **kecuali baris terakhir**.
- Tanggal dan nama harus memakai tanda kutip ganda `"`.
- `id` tidak boleh ada yang sama.
- Kalau webnya menampilkan "Data belum bisa dimuat", biasanya ada koma atau kutip yang kurang di `data.json`.

## 3. Kirim rekap ke orang tua

Buka nama murid, lalu pilih **Hari**, **Minggu**, atau **Bulan** di bagian *Rekap untuk orang tua*. Tekan **Unduh gambar**, lalu kirim lewat WhatsApp.

## Catatan privasi

Repository Public berarti siapa pun yang tahu linknya bisa membuka `data.json` dan melihat semua nama murid beserta kehadirannya. Pertimbangkan memakai nama panggilan atau inisial, dan jangan menaruh nomor telepon di `catatan`.
