# Ghost Report Waste (Web)

Web report waste PBB Mall Puri, tanpa video buang. Satu file `index.html`,
tanpa build step, siap deploy ke Vercel.

## Fitur

- Layar Kamera fullscreen: kamera belakang HP (getUserMedia) atau Galeri,
  frame panduan, foto wajib sebelum simpan. Foto dikompres otomatis sampai
  sekitar 90 KB per foto supaya localStorage browser (sekitar 5 MB) tidak
  cepat penuh; pemakaian penyimpanan foto ditampilkan di layar Riwayat.
  Kalau izin kamera browser ditolak, tombol berubah jadi Buka Kamera HP
  (kamera bawaan HP lewat input file), dan foto galeri diluruskan
  orientasinya (EXIF) supaya tidak miring.
- Barang/kode: BO QUAN SA `PBB-GRG-023`, GA LUI `PBB-GRG-025`,
  NEM NUONG `PBB-GRG-020`, plus tambah barang manual (tersimpan di browser).
- Qty dengan tombol −/+ dan satuan pcs / gram (desimal koma didukung).
- Kategori Fresh / Waste / Sisa Display, alasan, catatan.
- Simpan dengan pop-up konfirmasi Oke/Batal.
- Riwayat per tanggal (label Indonesia) dengan thumbnail foto, filter
  tanggal, cari barang/kode, tombol Semua, ringkasan hari ini.
- Status `menunggu kirim` -> `masuk form` sesudah ekspor.
- Foto otomatis terhapus dari browser setelah 30 hari (catatan tetap ada).
- Ekspor CSV / Share ke Sheet: CSV pemisah `;` + BOM UTF-8 supaya
  Google Sheets/Excel membacanya benar; di HP memakai share sheet Android.
- Ketuk catatan di riwayat untuk detail + hapus (konfirmasi Oke/Batal).

## Data

Semua catatan dan foto tersimpan lokal di `localStorage` browser HP yang
memakai web ini. Tidak ada server/database: tiap HP punya datanya sendiri,
dan menghapus data browser akan menghapus catatan. Ekspor CSV berkala
untuk cadangan dan untuk dimasukkan ke Sheet.

Sinkron otomatis ke Google Sheet belum ada; kalau nanti mau, perlu alamat
sheet/webhook (mis. Google Apps Script) lalu ditambahkan ke `index.html`.

## Deploy ke Vercel

Cara paling cepat:

1. Push folder ini ke repo GitHub, lalu di Vercel: Add New -> Project ->
   Import repo tersebut. Framework Preset: Other. Root Directory: folder
   ini kalau repo berisi folder lain. Build Command dan Output Directory
   dikosongkan.
2. Atau dari terminal di folder ini: `npx vercel --prod`
   (login Vercel sekali, ikuti prompt-nya).

`vercel.json` sudah disiapkan (cleanUrls + cache revalidate supaya update
langsung kebaca HP).

## Catatan kamera

Kamera browser hanya jalan di HTTPS (Vercel sudah HTTPS) atau localhost.
Kalau izin kamera ditolak/tidak tersedia, tombol berubah jadi Buka Kamera
HP; ketuk sekali lagi untuk membuka kamera bawaan HP lewat input file.
