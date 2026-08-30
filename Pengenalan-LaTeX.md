<h1 align="center">Mengenal LaTeX</h1>
<img src="https://github.com/user-attachments/assets/8cc0851a-0c59-4c32-9fbe-83962cc60a83" />

Bagi banyak orang, ketika berpindah dari _word processor_ ke LaTeX, mungkin rasanya seperti seorang pemrogram karena Anda harus mengetik kode untuk menyusun tulisannya (_ngoding_ karya tulis). Meski terlihat susah, Anda tidak perlu memusingkan diri dengan kode-kode tersebut karena terdapat setelan di dalam _template LaTeX_ yang dirancang khusus untuk memudahkan Anda menulis karya tulis sekaligus tetap menjaga kualitas tipografi dan efisiensi pemikiran ilmiah.

## Awal Kemunculan: Mengembalikan Estetika Tipografi

LaTeX tidak lahir begitu saja. Akar sejarahnya bermula dari kekecewaan Donald Knuth, seorang pakar ilmu komputer, terhadap kualitas cetak buku-bukunya pada akhir 1970-an. Atas kekecewaan tersebut, Knuth menciptakan _typesetting_ TeX untuk mendefinisikan pemformatan _low-level_ terhadap peletakan karakter dan spasi agar hasil cetak komputer terlihat seindah hasil cetak manual zaman dahulu.

Singkat cerita, pada awal 1980-an, Leslie Lamport mengembangkan LaTeX (Lamport TeX) sebagai kumpulan perintah-perintah tambahan di atas TeX. Tujuannya agar penulis hanya fokus menuliskan struktur dokumen (seperti judul, bab, dan kutipan).

## Pengaplikasian dan Penggunaan Utama

LaTeX memiliki kemampuan yang bagus dalam bidang penyusunan dokumen akademik/ilmiah dan memastikan bahwa revisi tidak akan merusak seluruh tata letak dokumen yang sudah disusun sejak lama, sehingga LaTeX menjadi standar yang kuat di banyak bidang yang menuntut ketelitian tinggi dalam penulisan, terutama matematika, fisika, ilmu komputer, dan sebagian bidang teknik. Di bidang lain seperti humaniora, ilmu sosial, atau bisnis, _word processor_ tetap lebih umum dipakai---bukan karena kualitasnya lebih rendah, tetapi karena kebutuhan kolaborasi dan alur kerjanya memang berbeda. LaTeX umumnya dipakai untuk pembuatan dokumen seperti berikut.

- **Jurnal Ilmiah & Konferensi**: Penerbit jurnal ilmiah dan konferensi umumnya menyediakan _template_ LaTeX (khusus terbitan) karena konsistensinya bagus saat menyusun buku dengan banyaknya kumpulan karya tulis.

- **Skripsi, Tesis, dan Disertasi**: Peneliti maupun orang yang sedang menyusun karya tulis merasa terbantu karena dapat mengelola ratusan halaman, ribuan sitasi, dan puluhan gambar tanpa risiko _file_ rusak (_corrupt_) saat dibuka di lain waktu---serta tidak akan mengganggu tampilan tulisan yang ada saat merevisi tulisannya.

- **Dokumentasi Teknis & Manual**: LaTeX juga digunakan oleh insinyur untuk membuat dokumentasi yang memiliki banyak _hyperlink_ untuk menunjuk ke referensi-referensi lain (referensi silang/_cross-reference_).

- **Buku Teks Matematika & Sains**: LaTeX sudah memiliki alat-alat penunjang bawaan (lewat paket seperti `amsmath`) untuk penulisan rumus matematika kompleks dengan kualitas ketikan yang baik dan konsisten di seluruh dokumen.

## Mengapa Akademisi Harus Mencoba LaTeX?

Dalam dunia akademik, kualitas tampilan sebuah dokumen mencerminkan ketelitian penulisnya. _Word processor_ modern sebenarnya sudah cukup jauh berkembang dan mampu menghasilkan dokumen yang rapi. Namun, LaTeX tetap unggul dalam hal konsistensi otomatis---detail-detail kecil yang di _word processor_ biasanya perlu diatur manual satu per satu, di LaTeX langsung diurus secara seragam ke seluruh dokumen tanpa Anda perlu memikirkannya lagi.

### _Ligature yang Konsisten Tanpa Perlu Diatur_

Pernahkah Anda memperhatikan saat huruf 'f' dan 'i' berdekatan, terkadang bagian atas huruf 'f' terlihat bertabrakan dengan titik pada 'i'? Dalam dunia tipografi, permasalahan ini disebut masalah _ligature_.

Sebenarnya, _word processor_ masa kini seperti Word atau Google Docs juga sudah mendukung ligatur untuk banyak _font_ modern (berbasis OpenType)---hanya saja fitur ini terkadang tidak aktif secara bawaan atau perlu diatur dulu lewat menu tertentu. Di LaTeX, mayoritas _typeface/font_ di dalamnya memiliki _ligature_ otomatis begitu Anda mulai mengetik. Kombinasi huruf seperti fi, fl, ffi, dan ffl langsung digabungkan menjadi satu _glif_ yang indah dan proporsional, tanpa perlu Anda cari-cari pengaturannya di menu.

### _Kualitas Simbolik dan Presisi Rumus Matematika_

Bagi akademisi di bidang sains, teknologi, maupun ekonomi, rumus matematika adalah inti dari dokumen. Pengolah kata modern (dengan _font_ matematika seperti Cambria Math) sebenarnya sudah cukup baik untuk kebutuhan dasar. Namun, saat rumus mulai kompleks---pecahan bertingkat, matriks besar, atau notasi campuran---konsistensi tampilannya lebih sulit dijaga dibanding LaTeX.

LaTeX (dengan bantuan paket seperti `amsmath`) memastikan setiap simbol memiliki bobot garis yang sama di seluruh dokumen. Tanda kurung, akar, dan integral akan memanjang secara dinamis mengikuti ukuran isinya, dengan hasil yang tajam pada resolusi berapa pun karena berbasis vektor. Hasilnya adalah tampilan matematis yang rapi dan konsisten, sesuai standar jurnal internasional ternama.

### _Pemutusan Kata dan Baris (Justification)_

_Word processor_ konvensional terkadang menciptakan spasi yang agak lebar di tengah kalimat saat Anda menggunakan format rata kanan-kiri (_justify_), terutama jika _hyphenation_ otomatis tidak diaktifkan. Ini bisa membuat baris-baris dalam paragraf panjang terasa kurang nyaman dibaca.

LaTeX memiliki sistem _hyphenation_ yang aktif secara bawaan dan memproses satu paragraf secara utuh (bukan baris per baris) untuk menentukan titik pemutusan kata terbaik menggunakan algoritma Knuth-Plass. Hasilnya adalah teks-teks di dalam paragraf yang padat, seragam, dan nyaman dipandang tanpa Anda perlu mengatur apa pun, mirip dengan tata letak buku-buku cetakan ternama.

### _Manajemen Referensi yang Lebih Andal_

Salah satu hal paling menyebalkan dalam menyusun karya tulis adalah ketika Anda menghapus atau merevisi satu rujukan (sitasi, gambar, tabel, kode program, dan lainnya) di tengah dokumen, lalu seluruh urutan daftar rujukannya menjadi kacau. Di _word processor_, Anda harus memeriksa ulang secara manual apakah setiap rujukan sudah sesuai dengan yang disebut di paragraf maupun di daftar rujukan halaman terakhir. Risiko salah sitasi atau salah rujuk cukup tinggi, apalagi untuk dokumen panjang.

LaTeX memiliki BibTeX/BibLaTeX, yaitu referensi (daftar pustaka) yang dikelola secara terpisah dalam _file_ `.bib`. Ada pula referensi `\label` yang dipasang sendiri ke gambar, tabel, rumus, atau kode program. Jika ada perubahan pada daftar rujukan atau kutipan, nomor atau alfabet pada rujukan yang dimaksud maupun daftar pustaka akan menyesuaikan sendiri secara otomatis. Tapi ya ingat lagi, ini bukan jaminan bebas kesalahan sepenuhnya---jika Anda salah ketik _key_ sitasi atau lupa menuliskan `\cite{...}`, kesalahan tetap bisa terjadi. Namun, risiko kesalahan akibat penomoran manual jauh berkurang dibanding mengelola rujukan atau daftar pustaka sendiri.

### _Konsistensi Struktur dan Fokus untuk Menulis_

Dalam pengolah kata biasa, Anda mungkin terbiasa menulis dan menyetel format bab dan subjudulnya sendiri-sendiri. Lalu, Anda mungkin terbiasa menekan tombol `Enter` beberapa kali atau memakai _page break_ untuk memindahkan bab ke halaman baru. Saat Anda menambah teks di bagian atasnya (dan tidak mengingat posisi _page break_-nya), posisi bab di bawahnya akan bergeser, terlongkap satu halaman, dan dapat merusak tata letak.

Di LaTeX, terutama dengan _template_ seperti ini, Anda hanya perlu menulis konten---dan desain sudah diurus secara terpisah. Saat ingin membuat bab pendahuluan, Anda cukup mengetik `\chapter{Pendahuluan}`, dan LaTeX akan menempatkan judul bab tersebut selalu berada di posisi yang tepat dengan format yang identik di setiap bab. Anda tidak perlu khawatir akan perubahan format yang tidak disengaja akibat salah klik atau tekanan tombol spasi yang berlebihan.

### _Informasi Penting yang Dapat Disimpan dan Dipanggil Layaknya Variabel_

Dalam _word processor_, Anda biasanya menuliskan informasi penting seperti nama Anda, nama dosen, nomor induk, kode kelas, kode mata kuliah, dan nama mata kuliah secara berulang-ulang di tempat atau halaman yang berbeda pula. Pengulangan tersebut dapat menambah-nambah kerjaan dan bisa salah tulis di bagian yang tidak Anda sadari.

Di LaTeX, Anda dapat menyimpan informasi penting tersebut selayaknya variabel. Ketika ingin menyimpan NIM 098765XXX, Anda bisa menyimpannya dengan memakai `\newcommand{\nim}{098765XXX}` dan dapat dipanggil/ditampilkan ke bagian yang Anda inginkan cukup dengan menulis `\nim`. Dengan demikian, data NIM Anda akan sama di semua halaman, serta lebih mudah diganti-ganti dari `\newcommand`-nya.



<h1 align="center">Istilah Dasar LaTeX</h1>
<img src="https://github.com/user-attachments/assets/8ce76ee6-5411-4349-8282-4f8071f5c62c" />

Untuk menguasai LaTeX, Anda perlu mengenali beberapa istilah dasar yang sering digunakan dalam proses penyusunan dokumen. Berbeda dengan pengolah kata biasa, LaTeX menggunakan pendekatan terstruktur yang memisahkan isi teks dengan instruksi format. Jika Anda mengenal bahasa _markup website_ seperti _HTML_, LaTeX akan menjadi lebih mudah untuk Anda kuasai.

## Anatomi Kode: _Command_, _Environment_, dan _Preamble_

Di dalam LaTeX, hampir semua pengaturan dilakukan melalui instruksi tertulis.

### _Comment (Komentar)_

_Comment_/komentar LaTeX diawali dengan tanda persen `%`. Semua kode maupun teks yang menjadi komentar tidak akan dieksekusi oleh LaTeX.

> Contoh
>
> ```latex
> % BAGIAN PEMBAHASAN
> \chapter{Pembahasan}
> 
> % lanjut besok lagi dah, ngantuk gweh
> ```

### _Command (Perintah)_

_Command_/perintah LaTeX diawali dengan tanda garis miring terbalik (_backslash_) `\` dan diikuti dengan nama perintah yang tersedia. Perintah memberi tahu LaTeX untuk melakukan tindakan tertentu, seperti `\chapter{...}` untuk membuat judul bab atau `\textbf{...}` untuk menebalkan teks.

> Perintah Langsung
>
> ```latex
> \NAMA_PERINTAH{ISI}
> ```

> Perintah dengan Pengaturan Tambahan
>
> ```latex
> \NAMA_PERINTAH[PENGATURAN1, PENGATURAN2, ...]{ISI}
> ```

### _Environment (Lingkungan)_

Blok kode _environment_ LaTeX diawali dengan `\begin{...}` dan diakhiri dengan `\end{...}`. _Environment_ digunakan untuk mengatur format pada area yang lebih luas, seperti saat membuat daftar poin (`itemize`), tabel (`table`, `tabular`, `tblr`, `talltblr`, `longtblr`), gambar (`figure`),  atau penulisan rumus matematika yang panjang (`align` dan `equation`).

> Perintah _Environment_ Langsung
>
> ```latex
> \begin{NAMA_ENVIRONMENT}
>     ISI
> \end{NAMA_ENVIRONMENT}
> ```

> Perintah _Environment_ dengan Penyetelan Wajib
>
> ```latex
> \begin{NAMA_ENVIRONMENT}{SETELAN_WAJIB}
>     ISI
> \end{NAMA_ENVIRONMENT}
> ```

> Perintah _Environment_ dengan Penyetelan Opsional dan Wajib
>
> ```latex
> \begin{NAMA_ENVIRONMENT}[SETELAN_OPSIONAL]{SETELAN_WAJIB}
>     ISI
> \end{NAMA_ENVIRONMENT}
> ```

### _Preamble (Preambul)_

_Preamble_ merupakan bagian yang terletak di paling atas dokumen, tepat sebelum `\begin{document}`. Di sinilah semua konfigurasi dilakukan, mulai dari menentukan jenis kertas (_documentclass_), setelan margin (_geometry_), ukuran _font_ (_documentclass_), hingga memanggil paket-paket tambahan yang diperlukan (_usepackage_).

> Contoh dalam _File_ `main.tex` Umumnya
>
> ```latex
> \documentclass[a4paper, 12pt]{article}
> 
> \usepackage[indonesian]{babel}
> \usepackage[margin=2.5cm]{geometry}
> \usepackage{graphicx}
> \usepackage{amsmath, amsthm, amssymb}
> \usepackage{chemfig}
> 
> % Preamble Sampai di Sini Saja
> \begin{document}
> ```


## Struktur Teknis: _Class_ dan _Package_

LaTeX bekerja secara modular (terbagi-bagi), artinya Anda bisa menambah atau mengurangi fitur sesuai kebutuhan.

### _Document Class_

Nama _file_ yang memuat _document class_ diakhiri dengan `.cls` yang menentukan "identitas" dokumen Anda. Misalnya, _class_ `article` untuk artikel tanpa bab, atau `report` untuk laporan yang memiliki bab (seperti skripsi atau makalah). _Template_ yang Anda gunakan ini sudah menetapkan kelas dokumen bernama `artikelmakalah`, yang memakai kelas `article` untuk _template_ Artikel dan Lembar Jawaban, serta memakai kelas `report` untuk _template_ Buku Tugas, Makalah, dan Makalah Lanjutan (Skripsi).

> Contoh dalam _File_ `main.tex` Umumnya
>
> ```latex
> \documentclass[a4paper, 12pt]{article}
> ```

> Contoh dalam _File_ `main.tex` _Template_ Ini
>
> ```latex
> \documentclass[mainfont=times]{artikelmakalah}
> ```

### _Package_ (Paket)

Nama _file_ paket diakhiri dengan `.sty` yang berfungsi sebagai "ekstensi" atau fitur tambahan. Bahkan fitur matematika lanjutan pun umumnya dipanggil lewat paket seperti `amsmath` atau `mathtools`. Jika Anda ingin menyisipkan gambar, Anda memerlukan paket `graphicx`. Jika ingin menulis rumus kimia, Anda menggunakan paket `chemfig`.

> Contoh dalam _File_ `main.tex` Umumnya
>
> ```latex
> \usepackage[indonesian]{babel}
> \usepackage[margin=2.5cm]{geometry}
> \usepackage{graphicx}
> \usepackage{amsmath, amsthm, amssymb}
> \usepackage{chemfig}
> ...
> ```


## Tipografi Tingkat Lanjut: _Ligature_ dan _Kerning_

Salah satu alasan mengapa hasil cetak LaTeX terlihat rapi secara konsisten adalah penanganan detail huruf yang otomatis dan tidak perlu diatur ulang setiap kali menulis dokumen baru.

### _Ligature (Ligatur)_

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/4c315b70-faf1-4e20-b672-bd7314fac932" />
</p>

Inilah fitur unggulan LaTeX dalam menjaga keindahan teks. Ligatur adalah penggabungan dua atau tiga huruf yang berdekatan menjadi satu simbol tunggal agar tidak terlihat bertabrakan. Contoh klasiknya adalah huruf `fi`, `fl`, atau `ff`. Tanpa ligatur, bagian atas huruf `f` bisa terlihat menempel pada titik huruf `i`. Di LaTeX, dua huruf tersebut secara otomatis digabungkan menjadi satu bentuk yang harmonis dan proporsional sejak awal tanpa perlu Anda aktifkan sendiri (asalkan _font_-nya mendukung).

### _Kerning_

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/f82a3447-cdfc-4543-a075-f6fec4ff56ff" />
</p>

_Kerning_ adalah pengaturan jarak antar-karakter. LaTeX memastikan bahwa jarak antara huruf seperti `A` dan `V` tidak terlihat terlalu renggang, sehingga teks tetap enak untuk dibaca karena terasa lebih alami dan tidak melelahkan mata.

## Proses Produksi: _Compilation_ dan _Engine_

Karena LaTeX menggunakan sistem _markup_, teks yang Anda ketik tidak langsung menjadi PDF, tetapi perlu melewati proses kompilasi terlebih dulu oleh mesin LaTeX-nya.

### _Compilation (Kompilasi)_

Kompilasi di dalam LaTeX merupakan proses pengubahan kode sumber (`.tex`) menjadi _file_ hasil akhir (biasanya `.pdf`). Selama proses ini, LaTeX membaca instruksi Anda, menghitung tata letak halaman, dan menyusun referensi.

### _Engine (Mesin)_

Mesin LaTeX adalah program yang menjalankan proses kompilasi. Terdapat beberapa jenis mesin seperti pdfLaTeX (paling umum dan ringan), XeLaTeX (unggul untuk penggunaan _font_ pribadi/kustom), dan LuaLaTeX (mendukung skrip Lua untuk kebutuhan yang lebih fleksibel---dan kebetulan digunakan dalam _template_ ini). Ketiganya punya keunggulan masing-masing tergantung kebutuhan dokumen Anda.

## Manajemen Referensi: _BibTeX_ dan _Citations_

LaTeX memudahkan Anda dalam mengelola daftar pustaka tanpa perlu mengetik nomor atau urutan secara manual.

BibTeX / BibLaTeX merupakan sistem manajemen _database_ referensi. Anda cukup menyimpan data buku atau jurnal dalam file terpisah berformat `.bib`, kemudian memanggilnya di dalam teks menggunakan perintah `\cite{...}`. LaTeX akan menyusun daftar pustaka secara otomatis di akhir dokumen sesuai dengan gaya sitasi yang Anda pilih.

## Urutan Tingkatan Judul (_Heading Levels_)

Dalam pengolah kata, umumnya Anda sudah kenal dengan istilah _heading 1, heading 2, heading 3,_ dan seterusnya. Akan tetapi, istilah _level_ tersebut memiliki nama yang berbeda, serta tidak semua _level_ dapat dipakai di semua jenis _class_ dokumen.

### _`\part{...}`_

Ini adalah tingkatan tertinggi. Biasanya hanya digunakan pada dokumen yang sangat tebal seperti buku teks atau disertasi yang memiliki beberapa bagian besar (misalnya: Bagian I: Dasar Teori, Bagian II: Implementasi). Penggunaan perintah ini tidak akan memulai bab baru, tetapi memberikan penanda pemisah besar. Tingkat judul `part` tidak akan dipakai dalam _template_ ini.

### `\chapter{...}` (Bab)

Perintah ini hanya tersedia pada jenis dokumen (_document class_) `report` dan `book`. Pada kelas `article` (yang sering dipakai mahasiswa untuk tugas atau jurnal---bukan makalah), tingkatan dimulai langsung dari `section`. Setiap bab baru biasanya akan dimulai pada halaman baru secara otomatis.

### `\section{...}` (Seksi/Subbab)

Ini adalah tingkatan utama dalam sebuah artikel ilmiah. Jika Anda menggunakan kelas `article`, inilah judul paling besar yang bisa Anda gunakan untuk membagi pembahasan (misalnya: Pendahuluan, Metodologi, Hasil).

### `\subsection{...}` (Sub-seksi/Sub-bagian)

Digunakan untuk memecah pembahasan di dalam satu seksi menjadi beberapa poin yang lebih mendalam.

### `\subsubsection{...}` (Sub-sub-seksi/Sub-sub-bagian)

Tingkatan di bawah `subsection`. Secara standar, judul pada tingkatan ini masih sering diberikan nomor (misal: 1.1.1), tergantung pada pengaturan penomoran _template_ yang Anda setel.

### `\paragraph{...}`

Meskipun namanya "_paragraph_", ini sebenarnya adalah perintah untuk judul kecil di _level_ bawah `subsubsection`. Perbedaannya, judul ini biasanya tidak diletakkan di baris terpisah, melainkan menyatu di awal baris paragraf tersebut (sering kali dicetak tebal).

### `\subparagraph{...}`

Tingkatan paling rendah dalam struktur dokumen LaTeX. Sangat jarang digunakan kecuali untuk dokumen hukum atau teknis yang membutuhkan rincian sangat mendalam hingga ke poin terkecil.

<p align="center">
<img width="250" alt="Kucing Pasir Proyek" src="https://github.com/user-attachments/assets/336a366c-9603-40de-8e9b-50e223eca2c7" />
</p>

---

Setelah membaca tulisan di atas, silakan lanjut membaca panduan pemakaian _template_ di halaman Wiki berikutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Pengenalan-&-Panduan-Pemakaian-Template">
<img alt="Static Badge" src="https://img.shields.io/badge/Pengenalan%20%26%20Panduan%20Pemakaian%20Template-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>