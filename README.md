# Website SMK Wahana Karya Surabaya — smkwksby.sch.id

Web baru meniru pola SMP IPIEMS: slider foto utuh, jam live WIB, running text pelan,
Profil + Sambutan Kepala Sekolah, Jurusan, Fasilitas, Ekstrakurikuler, Berita,
PPDB/SPMB 2027/2028, Galeri, Kontak, chatbot "Tanya Sekolah", admin online.

**Belum di-deploy.** Rencana akun: GitHub/Vercel/Supabase cakbudhisant@gmail.com.
Hosting lama (Entrepreneur Pro, Rp1.044.000/thn, habis 22 Feb 2027) dibiarkan;
migrasi DNS ke Vercel jangan mengubah MX/TXT email.

## Data asli yang dipakai
- Motto: TERAMPIL DAN BERKARAKTER
- Kepala Sekolah: Dibyo Dinarwo, S.T. · Waka: Moh. Ali Yahya, S.T.
- Jurusan: Multimedia (desain grafis, media cetak/interaktif, web, fotografi,
  animasi, film/video) & Teknik Pemesinan (CNC, bubut, frais, gerinda, sekrap)
- Visi: lulusan terampil, berkarakter, kompeten, siap kerja; misi: prestasi,
  keterampilan vokasi, karakter/budaya kerja, kerja sama DU/DI + pemerintah,
  keagamaan, profesionalisme pendidik
- Telepon: (031) 99017261
- Alamat (dari izin operasional): Jl. Mbah Wongso I, Dkh. Karang Ploso
  Bangkingan, Surabaya · NPSN 20532712 · berdiri 13 Februari 1986
- 7 foto asli web lama di `assets/` (outing-class, tim-futsal, pramuka,
  bagi-takjil, ldks, students-engineering, lulus) — EXIF/GPS dibuang,
  dikompres maks 1400px.

## Placeholder — wajib dilengkapi sekolah (jangan dianggap data resmi)
- [LOGO] logo sekolah bersih (tidak ada di web lama)
- [email sekolah], [nomor WA sekolah/panitia PPDB], [akun Instagram sekolah]
- [Kelurahan/Kecamatan/Kode Pos], [akreditasi resmi]
- Foto kepala sekolah + isi sambutan resmi (Admin > Teks)
- Foto/keterangan fasilitas: lab/studio Multimedia, bengkel Pemesinan,
  ruang kelas, perpustakaan, musholla, lapangan, lab komputer, UKS, kantin
- [daftar ekskul lain, foto, dan jadwal latihan resmi]
- PPDB: [tanggal & gelombang pendaftaran resmi], [jam layanan PPDB/TU],
  [tanggal pengumuman & daftar ulang], [rincian biaya resmi],
  [poster/brosur PPDB 2027/2028], jumlah pas foto

## Admin
- Mode lokal (config.js kosong): tombol Admin Website di footer, PIN awal
  **990172** (ganti lewat Admin > Teks). Perubahan hanya tersimpan di browser itu.
- Mode online (config.js terisi URL + publishable key Supabase):
  login email + password admin (cakbudhisant@gmail.com), berita/galeri/teks/
  sambutan tersimpan online, foto unggahan ke bucket `smwk-images`,
  tab PPDB menampilkan pendaftar + ubah status. Logout: tombol
  "🚪 Keluar Admin" di atas panel dan tab Data.
- Link reset password membuka form "Buat Password Baru" di web ini.

## Backend (Supabase)
1. Buat project baru (Singapore, Free) di akun cakbudhisant@gmail.com.
2. SQL Editor > query baru > tempel `supabase-schema.sql` > Run (sekali,
   jangan ditumpuk). Membuat admin_users (cakbudhisant@gmail.com),
   ppdb_pendaftar (publik hanya INSERT, anon tidak bisa SELECT),
   site_content, bucket publik `smwk-images`, bucket privat `ppdb-dokumen`.
3. Authentication: buat user cakbudhisant@gmail.com, kirim recovery agar
   admin membuat password sendiri; Site URL = domain web; matikan signup publik.
4. Isi `config.js` dengan project URL + publishable/anon key saja
   (JANGAN service_role/secret key), commit, deploy ulang.
5. Uji: daftar PPDB publik berhasil, anon SELECT kosong/ditolak, login admin
   bisa lihat pendaftar + simpan berita/foto/sambutan, logout, hapus data tes.

Catatan: pilihan jurusan pendaftar tersimpan di kolom `gelombang`
(Multimedia / Teknik Pemesinan).
