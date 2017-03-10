BosSTAN merupakan aplikasi yang didesain untuk memudahkan dalam melakukan pengelolaan keuangan sekolah pada tingkat Pemerintah Daerah. Pengguna aplikasi ini terdiri dari sekolah, Satuan Kerja Perangkat Daerah bidang pendidikan, dan Satuan Kerja Perangkat Daerah bidang pengelolaan keuangan daerah.
# System Requirement
Untuk dapat menggunakan aplikasi ini, maka dibutuhkan beberapa ketentuan yang harus diterapkan oleh pengguna baik itu sebagai sekolah maupun sebagai Pemerintah Daerah secara keseluruhan. Kebutuhan sistem ini berkaitan dengan Kebutuhan Umum dan Kebutuhan Aplikasi.
# General Requirement
Kebutuhan umum berkaitan dengan hal-hal umum yang harus dipersiapkan Pemerintah Daerah dan Sekolah. Hal-hal tersebut terdiri dari kodifikasi rekening (bagan akun standar), persyaratan dokumen, dan persyaratan pengguna.
## Kodifikasi Rekening
Untuk dapat menggunakan aplikasi BosSTAN, Pemerintah Daerah harus mempersiapkan bagan akun standar tersendiri untuk jenis penerimaan sekolah sesuai dengan kodifikasi penerimaan sekolah. Kodifikasi penerimaan sekolah adalah
1.	sisa tahun lalu (terdiri dari sisa kas pada Bendahara atas berbagai sumber dana);
2.	pendapatan rutin (terdiri atas pendapatan yang diterima secara rutin dari dinas pendidikan. Akun ini harus ditambahkan di bagan akun standar apabila bersumber dari non-APBD. Terdiri dari gaji, belanja barang/jasa, dan belanja lainnya);
3.	bantuan operasional sekolah;
4.	bantuan (terdiri dari dana dekon, TP, DAK, dan bantuan lain dari luar unsur sekolah);
5.	sumber pendapatan lainnya (terdiri dari sumbangan dan sumber lainnya yang tidak mengikat dari unsur sekolah).
Rincian dari tiap penerimaan sekolah tersebut bergantung pada ketentuan masing-masing sekolah, setiap rincian penerimaan harus memiliki satu akun pendapatan pada baganun standar.
## Persyaratan Dokumen
Dokumen pada aplikasi mengacu pada petunjuk teknis BOS dan Surat Edaran Kemendagri berkaitan dengan pelaporan BOS. Dokumen yang diperlukan terdiri dari
1.	Rencana Kegiatan dan Anggaran Sekolah (RKAS); 
2.	bukti penerimaan dan belanja;
3.	Surat Pertanggungjawaban (SPJ);
4.	Surat Permintaan Pengesahan Pendapatan dan Belanja (SP3B);
5.	Surat Pengesahan Pendapatan dan Belanja (SP2B);
6.	laporan untuk kebutuhan pelaporan BOS.
Dalam aplikasi BosSTAN, RKAS dirancang untuk melalui tiga tahapan dengan mengikuti masa tahun anggaran (bukan tahun ajaran). Tahapan pertama yaitu tahapan rencana/rancangan, pada tahapan ini diajukan rancangan RKAS untuk dilakukan reviu dan verifikasi oleh berbagai pihak. Tahapan kedua adalah RKAS induk yang ditetapkan sebagai dasar bagi sekolah melaksanakan kegiatan. Tahapan ketiga yaitu RKAS perubahan yang disusun oleh sekolah untuk menghadapi tahujaran baru.
## Persyaratan Pengguna
Untuk dapat menggunakan aplikasi, maka pengguna aplikasi minimal harus terdiri dari empat peran yaitu
1.	administrator,
2.	operator sekolah,
3.	operator SKPD bidang pendidikan,
4.	operator SKPD bidang pengelola keuangan.
# Application Requirement
Aplikasi BosSTAN menggunakan arsitektur server-client. Dalam arsitektur ini sarana yang digunakan terdiri dari satu komputer sebagai server dan komputer/device lain sebagai pengguna. Server dan client terhubung melalui jaringan baik secara daring/online maupun dengan menggunakan jaringan internal tertutup.
## Spesifikasi Client
Aplikasi BosSTAN adalah aplikasi berbasis web, sehingga tidak diperlukan instalasi khusus. Client cukup memiliki device yang terhubung ke server baik secara daring/online ataupun melalui jaringan internal. Untuk membuka aplikasi hanya diperlukan browser seperti Microsoft Edge, Internet Explorer, Firefox, Chrome, dan browser lainnya. Aplikasi berbasis web juga dapat dibuka melalui telepon selular pintar karena sudah mendukung tampilan berdesain responsif. Meskipun dapat dibuka melalui berbagai device, untuk dapat memberikan kenyamanan penggunaan terbaik maka diperlukan spesifikasi khusus berupa lebar resolusi device yang digunakan minimal 1200 px.
