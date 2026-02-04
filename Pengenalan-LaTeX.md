# Mengenal LaTeX

Bagi banyak orang, ketika berpindah dari _word processor_ ke LaTeX, mungkin rasanya seperti seorang pemrogram karena Anda harus mengetik kode untuk menyusun tulisannya (_ngoding_ karya tulis). Meski terlihat susah, Anda tidak perlu memusingkan diri dengan kode-kode tersebut karena terdapat setelan di dalam _template LaTeX_ yang dirancang khusus untuk memudahkan Anda menulis karya tulis sekaligus tetap menjaga kualitas tipografi dan efisiensi pemikiran ilmiah.

## Awal Kemunculan: Mengembalikan Estetika Tipografi

LaTeX tidak lahir begitu saja. Akar sejarahnya bermula dari kekecewaan Donald Knuth, seorang pakar ilmu komputer, terhadap kualitas cetak buku-bukunya pada akhir 1970-an. Atas kekecewaan tersebut, Knuth menciptakan _typesetting_ TeX untuk mendefinisikan pemformatan _low-level_ terhadap peletakan karakter dan spasi agar hasil cetak komputer terlihat seindah hasil cetak manual zaman dahulu.

Singkat cerita, pada awal 1980-an, Leslie Lamport mengembangkan LaTeX (Lamport TeX) sebagai kumpulan perintah-perintah tambahan di atas TeX. Tujuannya agar penulis hanya fokus menuliskan struktur dokumen (seperti judul, bab, dan kutipan).

## Pengaplikasian dan Penggunaan Utama

LaTeX memiliki kemampuan yang bagus dalam bidang penyusunan dokumen akademik/ilmiah dan memastikan bahwa revisi tidak akan merusak seluruh tata letak dokumen yang sudah disusun sejak lama, sehingga LaTeX menjadi standar dalam berbagai bidang yang menuntut kualitas hasil ketik terbaik. LaTeX umumnya dipakai untuk pembuatan dokumen seperti berikut.

- **Jurnal Ilmiah & Konferensi**: Penerbit jurnal ilmiah dan konferensi umumnya menyediakan _template_ LaTeX (khusus terbitan) karena konsistensinya bagus saat menyusun buku dengan banyaknya kumpulan karya tulis.

- **Skripsi, Tesis, dan Disertasi**: Peneliti maupun orang yang sedang menyusun karya tulis merasa terbantu karena dapat mengelola ratusan halaman, ribuan sitasi, dan puluhan gambar tanpa risiko _file_ rusak (_corrupt_) saat dibuka di lain waktu---serta tidak akan mengganggu tampilan tulisan yang ada saat merevisi tulisannya.

- **Dokumentasi Teknis & Manual**: LaTeX juga digunakan oleh insinyur untuk membuat dokumentasi yang memiliki banyak _hyperlink_ untuk menunjuk ke referensi-referensi lain (referensi silang/_cross-reference_).

- **Buku Teks Matematika & Sains**: LaTeX sudah memiliki alat-alat penunjang untuk penulisan rumus matematika kompleks dengan kualitas ketikan yang baik sehingga tidak memerlukan _mathtools_ tambahan.

## Mengapa Akademisi Harus Mencoba LaTeX?

Dalam dunia akademik, kualitas tampilan sebuah dokumen mencerminkan ketelitian penulisnya. _Word processor_ yang sering dipakai untuk menyusun dokumen karya tulis umumnya menghasilkan dokumen yang terlihat baik-baik saja, namun secara teknis memiliki "kecacatan visual" yang mengganggu estetika tipografi. LaTeX hadir untuk menyelesaikan permasalahan tersebut melalui pendekatan pemrograman yang lebih presisi.

### Kesempurnaan Tipografi dan _Ligature_

Pernahkah Anda memperhatikan saat huruf 'f' dan 'i' berdekatan, bagian atas huruf 'f' sering kali bertabrakan dengan titik pada 'i'? Dalam dunia tipografi, permasalahan ini disebut masalah _ligature_.

_Word processor_ (yang langsung Anda pakai) secara bawaan akan mengabaikan penggabungan karakter ini, sehingga teks terlihat "berdesakan" atau tidak harmonis di mata pembaca yang jeli. Dalam LaTeX, mayoritas _typeface/font_ di dalamnya memiliki _ligature_ otomatis. Kombinasi huruf seperti fi, fl, ffi, dan ffl digabungkan menjadi satu _glif_ yang indah dan proporsional, sehingga dokumen Anda seperti dibuat dengan cara yang profesional.

### Kualitas Simbolik dan Presisi Rumus Matematika

Bagi akademisi di bidang sains, teknologi, maupun ekonomi, rumus matematika adalah inti dari dokumen. Pengolah kata biasa sering kali menampilkan rumus yang tampak "cacat" secara visual.

Di _word processor_, Anda mungkin melihat garis pembagi pada pecahan yang terlalu tebal, simbol akar kuadrat yang tampak seperti tempelan, simbol integral yang tampak pecah (pixelated), atau tanda kurung yang tingginya tidak menutup seluruh isi persamaan sehingga terlihat terpotong. Selain itu, jarak antar-simbol umumnya kurang begitu konsisten, yang membuat rumusnya sulit untuk dibaca dengan cepat.

LaTeX secara bawaan telah memiliki alat penulisan rumus dan simbol matematika, sehingga setiap simbol memiliki bobot garis yang sama. Tanda kurung, akar, dan integral akan memanjang secara dinamis dengan lengkungan yang halus tanpa kehilangan resolusi. Hasilnya adalah tampilan matematis yang tajam, rapi, dan memenuhi standar estetika jurnal internasional ternama.

### Pemutusan Kata dan Baris (_Justification_)

_Word processor_ konvensional sering kali menciptakan spasi yang terlalu lebar di tengah kalimat saat Anda menggunakan format rata kanan-kiri (_justify_). _Word processor_ juga menghasilkan baris-baris yang jarak antar-katanya tidak seragam, yang secara psikologis melelahkan mata saat membaca paragraf panjang.

LaTeX memiliki sistem _hyphenation_ yang dapat memproses satu paragraf secara utuh untuk menentukan titik pemutusan kata (_hyphenation_) terbaik. Hasilnya adalah teks-teks di dalam paragraf yang padat, seragam, dan memiliki ukuran spasi yang nyaman dipandang, mirip dengan tata letak buku-buku cetakan universitas ternama.

### Manajemen Referensi yang Mutlak Akurat

Salah satu hal paling menyebalkan dalam menyusun karya tulis adalah ketika Anda menghapus atau merevisi satu rujukan (sitasi, gambar, tabel, kode program, dan lainnya) di tengah dokumen, lalu seluruh urutan daftar rujukannya menjadi kacau. Di _word processor_, Anda harus memeriksa ulang secara manual apakah setiap rujukan sudah sesuai dengan yang disebut di paragraf maupun di daftar rujukan halaman terakhir. Risiko salah sitasi atau salah rujuk sangat tinggi.

LaTeX memiliki BibTeX, yaitu referensi yang dikelola secara terpisah. Jika ada perubahan pada daftar rujukan atau kutipan, nomor atau alfabet pada rujukan yang dimaksud maupun daftar pustaka akan menyesuaikan sendiri dalam sekejap tanpa ada satu pun yang terlewat.

### Konsistensi Struktur dan Fokus untuk Menulis

Dalam pengolah kata biasa, Anda mungkin terbiasa menulis dan menyetel format bab dan subjudulnya sendiri-sendiri. Di sisi lain, Anda mungkin terbiasa menekan tombol `Enter` beberapa kali atau memakai _page break_ untuk memindahkan bab ke halaman baru. Saat Anda menambah teks di bagian atasnya (dan tidak mengingat posisi _page break_-nya), posisi bab di bawahnya akan bergeser, terlongkap satu halaman, dan dapat merusak tata letak.

Di LaTeX, terutama dengan _template_ seperti ini, Anda hanya perlu menulis konten---dan desain sudah diurus secara terpisah. Saat ingin membuat bab pendahuluan, Anda cukup mengetik `\chapter{Pendahuluan}`, dan LaTeX akan menempatkan judul bab tersebut selalu berada di posisi yang tepat dengan format yang identik di setiap bab. Anda tidak perlu khawatir akan perubahan format yang tidak disengaja akibat salah klik atau tekanan tombol spasi yang berlebihan.

### Informasi Penting yang Dapat Disimpan dan Dipanggil Layaknya Variabel

Dalam _word processor_, Anda biasanya menuliskan informasi penting seperti nama Anda, nama dosen, nomor induk, kode kelas, kode mata kuliah, dan nama mata kuliah secara berulang-ulang di tempat atau halaman yang berbeda pula. Pengulangan tersebut dapat menambah-nambah kerjaan dan bisa salah tulis di bagian yang tidak Anda sadari.

Di LaTeX, Anda dapat menyimpan informasi penting tersebut selayaknya variabel. Ketika ingin menyimpan NIM 098765XXX, Anda bisa menyimpannya dengan memakai `\newcommand{\nim}{098765XXX}` dan dapat dipanggil/ditampilkan ke bagian yang Anda inginkan cukup dengan menulis `\nim`. Dengan demikian, data NIM Anda akan sama di semua halaman, serta lebih mudah diganti-ganti dari `\newcommand`-nya.

# Istilah Dasar LaTeX

Untuk menguasai LaTeX, Anda perlu mengenali beberapa istilah dasar yang sering digunakan dalam proses penyusunan dokumen. Berbeda dengan pengolah kata biasa, LaTeX menggunakan pendekatan terstruktur yang memisahkan isi teks dengan instruksi format. Jika Anda mengenal bahasa _markup website_ seperti _HTML_, LaTeX akan menjadi lebih mudah untuk Anda kuasai.

## Anatomi Kode: _Command_, _Environment_, dan _Preamble_

Di dalam LaTeX, hampir semua pengaturan dilakukan melalui instruksi tertulis.

### _Comment_ (Komentar)

_Comment_/komentar LaTeX diawali dengan tanda persen `%`. Semua kode maupun teks yang menjadi komentar tidak akan dieksekusi oleh LaTeX.

### _Command_ (Perintah)

_Command_/perintah LaTeX diawali dengan tanda garis miring terbalik (_backslash_) `\` dan diikuti dengan nama perintah yang tersedia. Perintah memberi tahu LaTeX untuk melakukan tindakan tertentu, seperti `\chapter{...}` untuk membuat judul bab atau `\textbf{...}` untuk menebalkan teks.

### _Environment_ (Lingkungan)

Blok kode _environment_ LaTeX diawali dengan \begin{...} dan diakhiri dengan \end{...}. _Environment_ digunakan untuk mengatur format pada area yang lebih luas, seperti saat membuat daftar poin (`itemize`), tabel (`tabular`, `tblr`, `talltblr`, `longtblr`), gambar (`figure`),  atau penulisan rumus matematika yang panjang (`align` dan `equation`).

### _Preamble_ (Preambul)

_Preamble_ merupakan bagian yang terletak di paling atas dokumen, tepat sebelum `\begin{document}`. Di sinilah semua konfigurasi dilakukan, mulai dari menentukan jenis kertas (_documentclass_), setelan margin (_geometry_), ukuran _font_ (_documentclass_), hingga memanggil paket-paket tambahan yang diperlukan (_usepackage_).

## Struktur Teknis: _Class_ dan _Package_

LaTeX bekerja secara modular (terbagi-bagi), artinya Anda bisa menambah atau mengurangi fitur sesuai kebutuhan.

### _Document Class_

Nama _file_ yang memuat _document class_ diakhiri dengan `.cls` yang menentukan "identitas" dokumen Anda. Misalnya, _class_ `article` untuk artikel tanpa bab, atau `report` untuk laporan yang memiliki bab (seperti skripsi atau makalah). _Template_ yang Anda gunakan biasanya sudah menetapkan kelas dokumen tertentu agar tampilannya seragam, misalnya `article` untuk _template_ Artikel, Artikel Ilmiah, dan Lembar Jawaban Diskusi Tutorial.

### _Package_ (Paket)

Nama _file_ paket diakhiri dengan `.sty` yang berfungsi sebagai "ekstensi" atau fitur tambahan. Jika Anda ingin menyisipkan gambar, Anda memerlukan paket `graphicx`. Jika ingin menulis rumus kimia, Anda menggunakan paket `chemfig`.

## Tipografi Tingkat Lanjut: _Ligature_ dan _Kerning_

Salah satu alasan utama mengapa hasil cetak LaTeX terlihat jauh lebih profesional daripada pengolah kata biasa adalah penanganan detail huruf yang sangat teliti.

### _Ligature_ (Ligatur)

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/4c315b70-faf1-4e20-b672-bd7314fac932" />
</p>

Inilah fitur unggulan LaTeX dalam menjaga keindahan teks. Ligatur adalah penggabungan dua atau tiga huruf yang berdekatan menjadi satu simbol tunggal agar tidak terlihat bertabrakan. Contoh klasiknya adalah huruf `fi`, `fl`, atau `ff`. Di pengolah kata biasa, bagian atas huruf `f` sering kali menempel pada titik huruf `i`. Sedangkan pada LaTeX, dua huruf tersebut secara otomatis digabungkan menjadi satu bentuk yang harmonis dan proporsional.

### _Kerning_

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/f82a3447-cdfc-4543-a075-f6fec4ff56ff" />
</p>

_Kerning_ adalah pengaturan jarak antar-karakter. LaTeX memastikan bahwa jarak antara huruf seperti `A` dan `V` tidak terlihat terlalu renggang, sehingga teks tetap enak untuk dibaca karena terasa lebih alami dan tidak melelahkan mata.

## Proses Produksi: _Compilation_ dan _Engine_

Karena LaTeX menggunakan sistem _markup_, teks yang Anda ketik tidak langsung menjadi PDF, tetapi perlu melewati proses kompilasi terlebih dulu oleh mesin LaTeX-nya.

### _Compilation_ (Kompilasi)

Kompilasi di dalam LaTeX merupakan proses pengubahan kode sumber (`.tex`) menjadi _file_ hasil akhir (biasanya `.pdf`). Selama proses ini, LaTeX membaca instruksi Anda, menghitung tata letak halaman, dan menyusun referensi.

### _Engine_ (Mesin)

Mesin LaTeX adalah program yang menjalankan proses kompilasi. Terdapat beberapa jenis mesin seperti pdfLaTeX (paling umum), XeLaTeX (bagus untuk penggunaan _font_ pribadi), dan LuaLaTeX (versi paling modern dengan fleksibilitas tinggi---dan kebetulan digunakan dalam _template_ ini).

## Manajemen Referensi: _BibTeX_ dan _Citations_

LaTeX memudahkan Anda dalam mengelola daftar pustaka tanpa perlu mengetik nomor atau urutan secara manual.

BibTeX / BibLaTeX merupakan sistem manajemen _database_ referensi. Anda cukup menyimpan data buku atau jurnal dalam file terpisah berformat `.bib`, kemudian memanggilnya di dalam teks menggunakan perintah `\cite{...}`. LaTeX akan menyusun daftar pustaka secara otomatis di akhir dokumen sesuai dengan gaya sitasi yang Anda pilih.

## Urutan Tingkatan Judul (_Heading Levels_)

Dalam pengolah kata, umumnya Anda sudah kenal dengan istilah _heading 1, heading 2, heading 3,_ dan seterusnya. Akan tetapi, istilah _level_ tersebut memiliki nama yang berbeda, serta tidak semua _level_ dapat dipakai di semua jenis _class_ dokumen.

### `\part{...}`

Ini adalah tingkatan tertinggi. Biasanya hanya digunakan pada dokumen yang sangat tebal seperti buku teks atau disertasi yang memiliki beberapa bagian besar (misalnya: Bagian I: Dasar Teori, Bagian II: Implementasi). Penggunaan perintah ini tidak akan memulai bab baru, tetapi memberikan penanda pemisah besar.

### `\chapter{...}` (Bab)

Perintah ini hanya tersedia pada jenis dokumen (_document class_) `report` dan `book`. Pada kelas `article` (yang sering dipakai mahasiswa untuk tugas atau jurnal---bukan makalah), tingkatan dimulai langsung dari `section`. Setiap bab baru biasanya akan dimulai pada halaman baru secara otomatis.

### `\section{...}` (Seksi/Subbab)

Ini adalah tingkatan utama dalam sebuah artikel ilmiah. Jika Anda menggunakan kelas `article`, inilah judul paling besar yang bisa Anda gunakan untuk membagi pembahasan (misalnya: Pendahuluan, Metodologi, Hasil).

### `\subsection{...}` (Sub-seksi/Sub-bagian)

Digunakan untuk memecah pembahasan di dalam satu seksi menjadi beberapa poin yang lebih mendalam.

### `\subsubsection{...}` (Sub-sub-seksi/Sub-sub-bagian)

Tingkatan di bawah `subsection`. Secara standar, judul pada tingkatan ini masih sering diberikan nomor (misal: 1.1.1), tergantung pada pengaturan _template_ yang Anda gunakan.

### `\paragraph{...}`

Meskipun namanya "_paragraph_", ini sebenarnya adalah perintah untuk judul kecil di _level_ bawah `subsubsection`. Perbedaannya, judul ini biasanya tidak diletakkan di baris terpisah, melainkan menyatu di awal baris paragraf tersebut (sering kali dicetak tebal).

### `\subparagraph{...}`

Tingkatan paling rendah dalam struktur dokumen LaTeX. Sangat jarang digunakan kecuali untuk dokumen hukum atau teknis yang membutuhkan rincian sangat mendalam hingga ke poin terkecil.

---

Setelah membaca tulisan di atas, silakan lanjut membaca panduan pemakaian _template_ di halaman Wiki berikutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Pengenalan-&-Panduan-Pemakaian-Template">
<img alt="Static Badge" src="https://img.shields.io/badge/Pengenalan%20%26%20Panduan%20Pemakaian%20Template-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>