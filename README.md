# Katalog Bahan Ajar UT

Katalog pasangan **kode Bahan Ajar (BMP) ↔ mata kuliah ↔ program studi** untuk aplikasi
*UT Desktop Downloader*. Aplikasi mengunduh file ini saat dibuka untuk mengisi pilihan kode BMP.

| File | Isi |
|---|---|
| `katalog.json` | Data katalog (dibuat otomatis — jangan diedit manual) |
| `katalog.json.sig` | Tanda tangan digital Ed25519 atas `katalog.json` |

Sumber data: Katalog Program D3-S1 dan Katalog Program Magister Universitas Terbuka 2025-2026.

## Keamanan

Aplikasi **hanya menerima** `katalog.json` yang tanda tangannya cocok dengan kunci publik di
dalam aplikasi. File yang diubah tanpa kunci privat penandatangan akan ditolak, dan aplikasi
tetap memakai katalog sebelumnya. Kunci privat **tidak** disimpan di repo ini.

## Memperbarui katalog

1. Perbarui file Excel katalog di folder proyek.
2. Di folder `ut-desktop`, jalankan `npm run katalog` (membuat ulang `katalog.json` + `.sig`
   di sini dan di `ut-desktop/resources`).
3. Commit & push repo ini. Aplikasi pengguna mengambil versi baru saat dibuka berikutnya.

## Format `katalog.json`

```jsonc
{
  "format": 1,
  "version": "2026-12-07T07:03:39.910Z",   // waktu dibuat; versi lebih baru menggantikan yang lama
  "tahun": "2025-2026",
  "prodi": [{ "f": "FEB", "k": "83", "n": "Akuntansi (S1)", "j": "S1" }],   // fakultas, kode, nama, jenjang
  "bmp":   { "EKSI4312": "Sistem Informasi Akuntansi (Edisi 4)" },
  "mk":    [["EKSI4312", "EACC4207", "Sistem Informasi Akuntansi", 4, 3]] // BMP, kode MK, nama MK, indeks prodi, semester
}
```
