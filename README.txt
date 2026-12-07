SUARAKITA UPI - PROTOTIPE WEBSITE INTERAKTIF

CARA MENJALANKAN
1. Extract folder suarakita-upi.
2. Buka index.html menggunakan browser (Chrome/Edge/Firefox).
3. Mahasiswa: gunakan halaman login utama atau tombol Daftar.
4. Petugas: pilih tautan kecil “Login Admin” di bawah form login mahasiswa.
5. Pada halaman Login Admin, pilih unit Admin SEMA atau Admin Satgas / PPKPT, lalu masukkan akun yang diberikan pengelola.

AKUN PETUGAS UNTUK DEMO LOKAL
Akun ini hanya akun simulasi untuk presentasi. Akses admin dibuka melalui tautan “Login Admin” yang tidak ditampilkan sebagai pilihan utama.
- Admin SEMA: sema@suarakita.upi.edu | SemaDemo123!
- Admin PPKPT/Satgas: ppkpt@suarakita.upi.edu | PpkptDemo123!

ALUR FORM YANG DIPERBAIKI
1. Form Awal: jenis layanan, kategori, judul, lokasi.
2. Detail: uraian, informasi tambahan PPKPT, lampiran, dan pilihan sembunyikan identitas.
3. Konfirmasi: periksa ringkasan dan centang persetujuan sebelum mengirim.

PEMBAGIAN KEWENANGAN
- Admin SEMA hanya melihat dan menangani Pengaduan, Aspirasi, serta Kritik & Saran.
- Admin Satgas / PPKPT memiliki dashboard dan menu laporan tersendiri, serta hanya melihat dan menangani Pengaduan Kekerasan (PPKPT).
- Kedua admin tidak dapat melihat atau memperbarui laporan di luar kewenangannya.
- Password admin tidak dapat diubah sendiri. Admin mengirim permintaan melalui menu Pengaturan Akun Petugas, kemudian menghubungi Super User/pengelola sistem untuk verifikasi dan penerbitan password baru.

CATATAN PROTOTIPE
- Website ini dibuat untuk demonstrasi interaksi frontend sesuai arahan tugas dosen.
- Data akun, laporan, progres, dan permintaan perubahan password disimpan pada LocalStorage browser yang digunakan.
- Tidak ada backend/database server, sinkronisasi antarperangkat, pengiriman email otomatis, atau penyimpanan file lampiran sungguhan.
- Akun demo ditanam di JavaScript untuk kebutuhan simulasi, sehingga bukan mekanisme autentikasi aman untuk penggunaan nyata.
- Jangan gunakan data pribadi atau informasi sensitif sungguhan dalam demonstrasi.

REVISI AKSES
- Halaman mahasiswa tidak menampilkan pengaturan atau permintaan perubahan password admin.
- Admin SEMA dan Admin Satgas / PPKPT masuk melalui pilihan unit terpisah.
- Menu mahasiswa dan menu petugas dibatasi berdasarkan role akun; halaman pengaturan petugas tidak dapat dibuka dari akun mahasiswa.
- Jalur layanan PPKPT bagi mahasiswa tersedia melalui tombol “Akses layanan Satgas / PPKPT” di beranda.
