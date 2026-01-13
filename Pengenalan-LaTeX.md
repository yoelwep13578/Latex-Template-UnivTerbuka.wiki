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

Di LaTeX, terutama dengan _template_ seperti ini, Anda hanya perlu menulis konten---dan desain sudah diurus secara terpisah. Saat ingin membuat bab, Anda cukup mengetik `\chapter{Pendahuluan}`, dan LaTeX akan menempatkan judul bab tersebut selalu berada di posisi yang tepat dengan format yang identik di setiap bab. Anda tidak perlu khawatir akan perubahan format yang tidak disengaja akibat salah klik atau tekanan tombol spasi yang berlebihan.