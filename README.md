# Zopia AI harga: berapa biaya kreditnya, paket mana yang cukup, dan diskon apa yang masih berlaku?

Zopia AI menjual pemakaian dalam bentuk kredit. Potongan yang bisa dipastikan per pertengahan Desember 2026 ada dua kelompok: langganan bulanan 8% dan tahunan 12% yang berakhir 5 Januari 2027, lalu model Kling 25% dan Wan 3 50% yang berlaku sampai akhir Januari 2027. Harga dasar paketnya sendiri belum bisa dikonfirmasi. Halaman `/pricing` mengembalikan 404 saat dicek 11 November 2026, dan tautan "Pricing" di halaman depan cuma jangkar yang tidak menampilkan angka apa pun.

Jadi kamu bisa tahu berapa besar diskonnya, tapi belum bisa tahu harga awal yang didiskon tanpa masuk ke dalam aplikasi. Sisa artikel ini mengisi bagian yang masih bisa diverifikasi, supaya keputusan bayar tidak dibuat berdasarkan tebakan.

> **Ringkasnya:** kalau tujuanmu cuma mencoba edit gambar dan satu-dua klip video, daftar dulu, pastikan kredit gratisnya benar-benar masuk, lalu beli kredit sekecil mungkin selama diskon model masih terbuka. Jangan ambil paket tahunan sebelum tahu berapa kredit yang habis untuk satu video, karena angka itu tidak dipublikasikan di luar.

👉 [Lihat paket dan kredit Zopia yang tampil saat ini](https://zopia.ai/affiliate?aff=r6ZsoyWB)

## Tabel paket Zopia AI: apa yang benar-benar tertulis

Satu-satunya baris paket yang bisa dikutip dari halaman resmi adalah free signup dengan 50 credits. Untuk paket berbayar, nama paket, mata uang, harga, dan harga perpanjangan tidak tampil di halaman publik yang bisa dibaca saat pengecekan.

| Paket | Isi / kuota | Harga | Siklus | Tautan |
| --- | --- | --- | --- | --- |
| Free signup | 50 credits saat daftar, tanpa kartu kredit (klaim halaman depan) | Gratis | Sekali saat pendaftaran | [Mulai dari akun gratis](https://zopia.ai/affiliate?aff=r6ZsoyWB) |
| Paket berbayar | Tidak dipublikasikan, termasuk biaya kredit per model video | Tidak terbaca saat pengecekan 11 November 2026 | Bulanan atau tahunan, dengan diskon 8% / 12% sampai 5 Januari 2027 | [Cek harga di dalam akun](https://zopia.ai/affiliate?aff=r6ZsoyWB) |

Yang diketahui soal satuan biaya, semuanya dari satu ulasan pihak ketiga di Watcha (tanpa tanggal terbit, isinya merujuk peristiwa Mei, jadi lebih lama dari promo Desember 2026):

- **Zopia Ultra**: 250 kredit per juta token untuk input, 1.500 kredit untuk output.
- **Zopia Pro**: 75 kredit input, 450 kredit output per juta token.
- DeepSeek V4 Pro dan V4 Flash juga tersedia sebagai pilihan model teks.

Angka ini bukan harga resmi yang dipublikasikan Zopia, dan tidak ada padanan rupiahnya di sumber mana pun.

## Berapa kredit yang habis untuk satu video?

Tidak ada halaman resmi yang mencantumkan biaya kredit per model video, baik untuk Kling, Wan 3, maupun Seedance. Artinya biaya per detik output tidak bisa dihitung dari luar, dan siapa pun yang memberimu angka pasti soal "satu video 10 detik = X kredit" sedang menebak.

Yang bisa dikutip cuma pengalaman pengulas Watcha. Dia menyebut paket awal 112 yuan hanya memberi 1.600 kredit, sementara paket mahal berada di kisaran 0,07 yuan per kredit. Dengan rasio itu, 1.600 kredit disebut "mungkin tidak cukup untuk satu film pendek utuh". Ulasan yang sama mencatat saldo sudah terpotong **-0,87 kredit** tepat setelah mendaftar, sebelum ada karya dibuat, dengan keterangan inisialisasi workspace memicu panggilan model teks.

Angka yuan itu berguna sebagai perbandingan relatif, bukan sebagai daftar harga. Jangan mengonversinya ke rupiah dan menganggapnya tarif resmi, karena tidak ada sumber nilai tukar atau penetapan harga lokal di dalamnya.

## Kredit gratis: 50 atau nol?

Tiga versi beredar, dan ketiganya perlu kamu cocokkan sendiri sebelum membayar.

1. **Halaman depan Zopia**, dikutip pemeriksaan 11 November 2026: "50 credits on signup · no credit card · instant access".
2. **FAQ resmi** yang dikutip ulasan Watcha: pengguna baru mendapat kredit gratis pertama dan bisa mencoba semua model.
3. **Pengalaman pengulas Watcha**: saldo setelah daftar adalah nol, dan untuk ikut klaim kredit harian pun harus top up dulu jadi anggota.

Dua yang pertama berasal dari pihak Zopia, yang ketiga dari pengguna. Tidak ada cara memastikan mana yang berlaku untuk akunmu tanpa mendaftar dan melihat saldo serta riwayat transaksi. Kalau setelah daftar saldonya nol padahal kamu datang karena janji 50 kredit, itu informasi yang layak ditanyakan ke dukungan sebelum mengisi saldo.

👉 [Buka Zopia dan cek saldo kredit setelah daftar](https://zopia.ai/affiliate?aff=r6ZsoyWB)

## Yang kamu bayar: kemampuan gambar Seedream 5.5

Seedream 5.5 adalah model gambar dan editing dari ByteDance yang masuk ke Zopia pada malam 12 November 2026 waktu Singapura. Promo peluncurannya 40% off, dihitung sebagai 60% dari tarif standar platform, berlaku 30 hari sejak model tersedia. Jendela 30 hari itu berakhir sekitar pertengahan Desember 2026, jadi kemungkinan besar sudah tutup saat artikel ini dibaca. Tanggal pasti dan harga pakainya ditampilkan di dalam Zopia, dan Zopia sendiri menyatakan diskon ini bukan harga BytePlus API.

Tiga kemampuan yang jadi alasan model ini relevan untuk kerja harian:

- **Multi-turn editing.** ByteDance melaporkan konsistensi visual terjaga sampai 100 edit berurutan dalam pengujian internal mereka. Itu hasil tes internal, bukan jaminan bahwa gambarmu akan utuh melewati seratus permintaan.
- **Output RGBA transparan.** Hasil berupa PNG dengan kanal alpha asli, berguna untuk potongan produk, stiker, karakter, dan elemen UI yang mau ditempel ke latar lain. Cek hasil unduhan, bukan cuma pratinjau, karena pola kotak-kotak yang digambar ke dalam gambar berbeda dari alpha channel sungguhan.
- **Dekomposisi layer.** Maksimal 100 PNG: satu gambar dasar plus sampai 99 layer, masing-masing dengan alpha. Cocok untuk memindahkan elemen poster ke layout lain.

Batasannya perlu disebut: tidak ada ekspor PSD native atau file Figma siap pakai, dan layer teks hasil pemisahan bukan teks font yang bisa langsung diedit sebagai tipografi.

Contoh pemakaian yang didokumentasikan Zopia menunjukkan pola yang jelas. Kursi tiup oranye diubah jadi biru, lalu jadi versi material metalik, dengan bentuk dan sudut kamera dipertahankan. Poster 3:4 diubah ke 16:9 sambil menjaga orang dan headline "PLAY WITH POSSIBILITY" tetap terbaca. Untuk interior, contoh perintahnya "Change only the sofa upholstery to warm beige linen…" dengan instruksi mempertahankan bentuk sofa, posisi jendela, dan arah cahaya.

## Batasan yang tidak muncul di halaman jualan

**Uang tidak bisa kembali.** Ketentuan resmi Zopia menulis: "All fees are non-refundable except as required by law". Tidak ada masa uji coba berbayar yang bisa dibatalkan untuk mendapatkan dana kembali.

**Generasi gagal tidak dijelaskan.** Tidak ada pernyataan publik apakah kredit tetap terpotong kalau render gagal. Ini penting untuk video, karena satu percobaan bisa memakan porsi kredit yang besar.

**Akun bisa dihapus.** Situs menyebut "We may delete your account and content after 30 days", jadi simpan hasil karyamu di luar platform.

**API publik tidak ditemukan.** Pemeriksaan 11 November 2026 tidak menemukan dokumentasi API di zopia.ai. Halaman depan justru menyebut integrasi OpenClaw yang bisa memicu alur kerja secara programatik. Kalau API jadi syarat untuk produkmu, konfirmasi langsung ke Zopia sebelum membeli paket besar.

**Konten paket berbayar boleh dipakai komersial**, sesuai pernyataan resmi mereka.

**Soal performa**, ulasan Watcha menyebut situs lambat dan kanvasnya tidak terasa seperti kanvas tak terbatas, dengan zoom dan interaksi yang kurang mulus. Ini opini satu pengguna, bukan hasil pengukuran.

**Harga rupiah dan pembayaran lokal** tidak dijelaskan di sumber mana pun. Tidak ada informasi apakah tersedia mata uang Indonesia, metode bayar lokal, atau antarmuka berbahasa Indonesia. Situsnya berbahasa Inggris, jadi anggarkan waktu untuk menyesuaikan.

👉 [Cek ketentuan dan paket sebelum top up pertama](https://zopia.ai/affiliate?aff=r6ZsoyWB)

## Pembanding singkat

**LibTV** disebut dalam ulasan yang sama memberi 4.500 kredit untuk 169 yuan. Dengan patokan paket awal Zopia 1.600 kredit seharga 112 yuan, harga per kredit Zopia kira-kira dua kali lipat. Angka ini dari satu sumber tanpa tanggal, jadi pakai sebagai indikasi kasar.

**Makernice** adalah platform API, bukan studio agen. Isinya 23 model video dan gambar dari ByteDance, Kuaishou, MiniMax, Alibaba, dan Sand.ai, dibayar prabayar dalam dolar dengan tarif per detik output. Minimum top up $15 dan maksimum $1.000 per transaksi, saldo tidak kedaluwarsa, tanpa tier gratis dan tanpa langganan. Setiap generasi diberi harga lebih dulu dan dikunci 12 menit; generasi gagal tidak ditagih, kecuali output jadi yang diblokir moderasi.

Perbedaannya soal model bisnis. Zopia menjual alur kerja agen di browser, Makernice menjual akses model mentah lewat kode. Kalau kamu tidak akan menulis skrip, Zopia lebih masuk akal. Kalau justru butuh memanggil model dari aplikasi sendiri, Makernice atau platform API lain adalah tempatnya.

## Cara memilih, tergantung apa yang mau kamu buat

**Hanya ingin mencoba edit gambar.** Daftar, pastikan kredit gratis masuk, lalu beli kredit sekecil yang tersedia. Fokus ke Seedream 5.5 dan cek apakah diskon peluncurannya masih berjalan di dalam akun. Jangan ambil komitmen tahunan untuk kebutuhan sesekali.

**Rutin produksi video pendek.** Paket tahunan dengan diskon 12% masih berlaku sampai 5 Januari 2027, dan diskon model Kling 25% serta Wan 3 50% berlaku sampai akhir Januari 2027. Dua diskon ini bisa bertumpuk dalam periode yang sama. Sebelum memilih durasi langganan, hitung dulu berapa kredit yang habis untuk satu video, karena angka itu hanya terlihat setelah kamu mencoba.

**Butuh API untuk produk sendiri.** Zopia bukan pilihan pertama selama dokumentasi API-nya belum bisa diverifikasi.

Dua hal yang perlu kamu konfirmasi sendiri sebelum mengisi saldo: apakah 50 kredit benar-benar masuk ke akunmu, dan apakah generasi yang gagal tetap memotong kredit. Jawaban atas keduanya menentukan berapa biaya sebenarnya per video, dan keduanya belum dijawab di halaman publik mana pun.

👉 [Mulai dari paket terkecil di Zopia dan lihat harga yang tampil di akunmu](https://zopia.ai/affiliate?aff=r6ZsoyWB)
