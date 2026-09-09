> [!NOTE]
> Anda sedang membaca panduan _template_ untuk versi 2. Jika masih menggunakan versi 1 (`1.3.2` atau di bawahnya), kunjungi panduan pemakaian _template_ versi 1.

Setelah membaca halaman Pengenalan LaTeX mengenai istilah-istilah dasarnya, kini Anda siap untuk menyusun dokumen LaTeX dengan _template_ ini.



<h1 align="center">Panduan <i>Template</i></h1>
<img src="https://github.com/user-attachments/assets/1d29ecb5-ddc2-49d1-8ef9-918a12ba8225" />

## Struktur Proyek dan _File_-nya

Isian _folder template_ yang telah Anda siapkan sebelumnya akan terlihat seperti ini. _Template_ versi 2 menggunakan _document class_ tersendiri bernama `artikelmakalah` untuk menjadi pemroses setelan _template_-nya.

```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView-beta
image// ## Tempat simpan gambar
pdf// ## Tempat simpan dokumen PDF
preset// 
section// ## Tempat simpan bab/bagian dokumen yang dipecah-pecah
artikelmakalah.cls ## Pemroses pengaturan
indonesian.lbx ## Lokalisasi bib utama Bahasa Indonesia
indonesian-apa6.lbx ## Lokalisasi bib Bahasa Indonesia untuk APA 6
indonesian-apa.lbx ## Lokalisasi bib Bahasa Indonesia untuk APA 7
indonesian-ieee.lbx ## Lokalisasi bib Bahasa Indonesia untuk IEEE
glossary.tex ## Penyimpan daftar istilah (glosarium)
main.tex :::highlight ## File utama sebagai pemersatu
reference.bib ## Penyimpan referensi/daftar pustaka
variable.tex ## Penyimpan data penting
```

<p align="center"><i>Jika diagram Mermaid tidak tampil, silakan refresh/reload web ini.</i></p>

- `artikelmakalah.cls`

  _File_ ini merupakan kelas dokumen (_document class_) yang mempersiapkan sebagian besar setelan untuk _template_ ini, sekaligus memproses setelan yang Anda tulis pada _file_ `main.tex`.

- `glossary.tex`

  _File_ ini menyimpan daftar istilah yang digunakan dalam karya tulis Anda. Istilah dapat berupa kata atau singkatan yang perlu ditulis sebagai pengetahuan tambahan agar pembaca mengerti maksud istilah itu. Cara menulisnya hampir mirip dengan format BibTeX.

- `main.tex`

   _File_ ini merupakan _file master_/utama yang berisi setelan _template_ dan pemanggilan _file_ `.tex` lain, yang menyatukan semua bagian dokumennya.

- `variable.tex`

   _File_ ini menyimpan keterangan data penting seperti nama Anda, nama tutor pengampu, tahun, tanggal, kode & nama mata kuliah, kode & program studi, dan lainnya. Anda dapat mengganti keterangan informasi tersebut di _file_ ini.

- `reference.bib`

  _File_ ini menyimpan daftar referensi dalam format BibTeX. Anda dapat menambahkan referensinya dengan menulis sendiri sesuai format BibTeX, memperoleh kode _citation_ BibTeX dari sumber referensi yang Anda gunakan, maupun menggunakan _reference manager_ (seperti Zotero atau Mendeley).

- **_Folder_ `image`**

  _Folder_ ini digunakan menyimpan kumpulan gambar. Anda dapat memasukkan gambar-gambar yang diperlukan untuk karya tulis ke dalam _folder_ ini.

- **_Folder_ `pdf`**

  _Folder_ ini digunakan untuk menyimpan kumpulan dokumen maupun gambar berformat `.pdf`. Anda dapat memasukkan dokumen lampiran seperti naskah soal maupun gambar grafik, tabel, dan sejenisnya dari hasil kompilasi program lain (berformat `.pdf`) sesuai keperluan karya tulis ke dalam _folder_ ini.

- **_Folder_ `preset`**

  _Folder_ ini menyimpan beberapa _file_ `.tex` lain yang memuat fitur-fitur tambahan _template_ ini.

- **_Folder_ `section`**

  _Folder_ ini berisi _file_ `.tex` yang merupakan bagian-bagian utama dari karya tulis. Di dalam _folder_ inilah Anda dapat memfokuskan diri untuk menulis isi tulisannya di _file_ `.tex` (bagian) yang tersedia.

  <details>
  <summary>Lembar Jawaban</summary>
  
  Bagian yang tersedia pada _template_ **Lembar Jawaban** adalah seperti ini:

  - `title.tex` adalah bagian judul di bagian atas dokumen yang berisi keterangan mata kuliah, sesi/penugasan, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `soal.tex`adalah bagian Soal. Anda dapat menuliskan soal dengan menyalin tulisan dari naskah soal maupun melampirkan naskah soalnya (seperti gambar) dengan `\includegraphics` di _file_ ini.

  - `jawaban.tex` adalah bagian Jawaban. Anda dapat menuliskan jawabannya di _file_- ini.

  - `lampiran.tex` adalah bagian Lampiran. Lampiran dapat dipakai untuk memuat data atau dokumen pendukung yang terlalu panjang atau detail jika dimasukkan ke dalam teks utama.
  
  </details>
  
  <details>
  <summary>Buku Tugas</summary>
  
  Bagian yang tersedia pada _template_ **Buku Tugas** adalah seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo kampus, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `soal.tex`adalah bagian Soal. Anda dapat menuliskan soal dengan menyalin tulisan dari naskah soal maupun melampirkan naskah soalnya (seperti gambar) dengan `\includegraphics` di _file_ ini.

  - `jawaban.tex` adalah bagian Jawaban. Anda dapat menuliskan jawabannya di _file_- ini.

  - `lampiran.tex` adalah bagian Lampiran. Lampiran dapat dipakai untuk memuat data atau dokumen pendukung yang terlalu panjang atau detail jika dimasukkan ke dalam teks utama.
  
  </details>

  <details>
  <summary>Makalah</summary>

  _Template_ ini menggunakan Makalah empat bab. Bagian yang tersedia pada _template_ **Makalah** di antaranya seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo kampus, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `kata-pengantar.tex` adalah bagian Kata Pengantar. Tulislah isian kata pengantar di _file_ ini.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `kajian-teori.tex` adalah bagian Kajian Teori atau Kajian Pustaka. Tulislah isi kajian teori/pustaka di _file_ ini. Anda juga bisa mengganti namanya menjadi Kajian Pustaka dengan mengubah `\chapter{Kajian Teori}` menjadi `\chapter{Kajian Pustaka}` jika diperlukan.

  - `metode.tex` adalah bagian Metode. Tulislah isi metode di _file_ ini.

  - `pembahasan.tex` adalah bagian Pembahasan. Tulislah isi pembahasan di _file_ ini.

  - `penutup.tex` adalah bagian Penutup. Tulislah isi penutup di _file_ ini.

  - `ucapan-terima-kasih.tex` adalah bagian Ucapan Terima Kasih atas bantuan yang Anda terima selama proses penyusunan karya tulis ilmiah. Tulislah isi ucapan terima kasih di _file_ ini.

  - `lampiran.tex` adalah bagian Lampiran. Lampiran dapat dipakai untuk memuat data atau dokumen pendukung yang terlalu panjang atau detail jika dimasukkan ke dalam teks utama.

  </details>

  <details>
  <summary>Makalah Lanjutan (Skripsi)</summary>

  Bagian yang tersedia pada _template_ **Makalah Lanjutan (Skripsi)** di antaranya seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo kampus, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `abstrak-id.tex` adalah bagian Abstrak dalam Bahasa Indonesia ber-metadata, yang mengandung nama penulis, _e-mail_ korespondensi, satu paragraf yang menjelaskan abstrak, dan kata kunci. Tulislah abstrak/ringkasannya di sini. Untuk mengganti nama, korespondensi, dan judul, gantilah dari _file_ `variable.tex`.

  - `abstract-en.tex` adalah bagian Abstrak dalam Bahasa Inggris ber-metadata. Tulislah abstrak/ringkasannya di sini. Untuk mengganti nama, korespondensi, dan judul, gantilah dari _file_ `variable.tex`.

  - `lembar-pengesahan.tex` adalah bagian Lembar Pengesahan untuk membuktikan bahwa karya tulis Anda sudah ditinjau dan disetujui oleh pembimbing. Anda dibolehkan mengubah sedikit narasi yang ada di dalamnya.

     > Jika ada nama dan nomor induk yang diharuskan tulis tangan, Anda bisa mengubah pengisian otomatisnya menjadi titik-titik dengan membuka _comment_ (tanda persen yang menghalangi di depan) `\renewcommand` kode ini:
     >
     > ```latex
     > % --- Data Variabel dan Tulis Tangan ---
     > %
     > %     Silakan hapus tanda "%" yang menghalangi perintah
     > %     \renewcommand ini untuk mengganti variabel menjadi 
     > %     bidang pengisian tulis tangan
     > %
     > %\renewcommand{\namaMahasiswa}{(\dotsfill{5cm}{.25cm})\vspace{.4cm}}
     > %\renewcommand{\nimMahasiswa}{\dotsfill{3cm}{.25cm}\vspace{.4cm}}
     > %\renewcommand{\namaPembimbing}{(\dotsfill{5cm}{.25cm})\vspace{.4cm}}
     > %\renewcommand{\nipPembimbing}{\dotsfill{3cm}{.25cm}\vspace{.4cm}}
     > % --------------------------------------
     > ```

  - `lembar-pernyataan.tex` adalah bagian Lembar Pernyataan untuk menunjukkan bahwa karya tulis ini ditulis oleh Anda (baik sebagai penulis atau rangkap kerja juga sebagai peneliti) serta tidak plagiat. Tidak plagiat bukan berarti 0% karena sesungguhnya penulis dituntut menggunakan sumber referensi, dan itu artinya tidak 100% original. Originalitas hanyalah banyak pencolongan yang sulit dideteksi. Anda boleh mengubah atau menulis kembali lembar pernyataan bebas plagiasi sesuai kebutuhan di _file_ ini.

     > Jika ada tempat tanggal lahir, nama, dan nomor induk yang diharuskan tulis tangan, Anda bisa mengubah pengisian otomatisnya menjadi titik-titik dengan membuka _comment_ (tanda persen yang menghalangi di depan) `\renewcommand` kode ini:
     >
     > ```latex
     > % --- Data Variabel dan Tulis Tangan ---
     > %
     > %     Silakan hapus tanda "%" yang menghalangi perintah 
     > %     \renewcommand ini untuk mengganti variabel menjadi 
     > %     bidang pengisian tulis tangan
     > %
     > %\renewcommand{\tempatTanggal}{\dotsfill{2cm}{.25cm}, \dotsfill{3cm}{.25cm}\vspace{.3cm}}
     > %\renewcommand{\namaMahasiswa}{(\dotsfill{5cm}{.25cm})\vspace{.3cm}}
     > %\renewcommand{\nimMahasiswa}{\dotsfill{3cm}{.25cm}\vspace{.3cm}}
     > % --------------------------------------
     > ```

  - `kata-pengantar.tex` adalah bagian Kata Pengantar. Tulislah isian kata pengantar di _file_ ini.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `landasan-teori.tex` adalah bagian Landasan Teori. Tulislah isi landasan teori di _file_ ini. Anda juga bisa mengganti namanya menjadi yang lain dengan mengubah `Landasan Teori` pada bagian `\chapter{Landasan Teori}` jika diperlukan.

  - `metode.tex` adalah bagian Metode. Tulislah isi metode penelitian di _file_ ini.

  - `hasil-dan-pembahasan.tex` adalah bagian Hasil dan Pembahasan. Tulislah isinya di _file_ ini.

  - `penutup.tex` adalah bagian Penutup yang dinamai dengan bab Kesimpulan dan Saran. Tulislah isinya di _file_ ini. Anda juga bisa mengganti namanya menjadi Penutup dengan mengubah `Kesimpulan dan Saran` pada bagian `\chapter{Kesimpulan dan Saran}` jika diperlukan.

  - `lampiran.tex` adalah bagian Lampiran. Lampiran dapat dipakai untuk memuat data atau dokumen pendukung yang terlalu panjang atau detail jika dimasukkan ke dalam teks utama.

  </details>

  <details>
  <summary>Artikel Ilmiah</summary>

  Bagian yang tersedia pada _template_  **Artikel Ilmiah** di antaranya seperti ini:

  - `title.tex` adalah bagian di atas dokumen yang berisi judul, nama penulis (dan pembimbing jika ada), afiliasi, dan _email_ korespondensi. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `abstrak.tex` adalah bagian Abstrak (berupa satu paragraf disertai kata kunci, diletakkan setelah judul & afiliasi dan sebelum Pendahuluan). Tulislah abstrak/ringkasannya di sini.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `metode-kerangka-pikir.tex` adalah bagian Metode Penelitian---tapi ada kalanya juga bagian kedua ini merupakan Kerangka Pikir.  Tulislah isi metode penelitian atau kerangka pikir di _file_ ini. Anda juga bisa mengganti Metode menjadi Kerangka Pikir dengan mengubah `\section{Metode}` menjadi `\section{Kerangka Pikir}`.

  - `hasil-dan-pembahasan.tex` adalah bagian Hasil dan Pembahasan. Tulislah isinya di _file_ ini.

  - `simpulan.tex` adalah bagian Penutup yang dilangsungkan menjadi Kesimpulan. Tulislah isi kesimpulan di _file_ ini.

  - `ucapan-terima-kasih.tex` adalah bagian Ucapan Terima Kasih atas bantuan yang Anda terima selama proses penyusunan karya tulis ilmiah. Tulislah isi ucapan terima kasih di _file_ ini.

     > Jika artikel Anda membutuhkan bagian ini, bukalah _comment_ (tanda persen yang menghalangi di depan) pada kode `\input` di `main.tex`:
     >
     > ```latex
     > %\input{section/ucapan-terima-kasih.tex}
     > ```

  - `lampiran.tex` adalah bagian Lampiran. Lampiran dapat dipakai untuk memuat data atau dokumen pendukung yang terlalu panjang atau detail jika dimasukkan ke dalam teks utama.

  </details>


## Spesifikasi dan Setelan Dokumen (Bawaan)

### _Artikel Ilmiah_

- Ukuran Kertas: A4
- Ukuran Margin: 2,5 cm semua sisi (kiri, bawah, kanan, atas)
- Ukuran _Indent_: 1 cm
- _Font & Typeface_:
  - _Serif_/Utama: Times New Roman
  - _Sans Serif_: Latin Modern Sans
  - _Monospace_: Latin Modern Mono
  - Matematika: XITS Math (menyerupai Times atau Times New Roman)
- _Line Spacing_:
  - 1,0 untuk _heading_, judul, afiliasi penulis, abstrak, kata kunci, keterangan gambar/tabel/kode, sumber gambar/tabel/kode, catatan/_footnote_ tabel
  - 1,5 untuk keseluruhan isi dokumen (setelah halaman sampul sampai akhir)
- Ukuran _Font_:
  - ≈14 pt untuk judul artikel
  - ≈17-12 pt untuk _heading_. Batas ukuran dapat menurun menjadi ≈14-12 pt jika memakai pengaturan `seccompact`
  - 12 pt sebagai ukuran tulisan utama di seluruh isi dokumen.
  - 11 pt untuk keterangan gambar/tabel/kode, sumber gambar/tabel/kode, dan _footnote_ tabel
  - 10 pt untuk kata kunci dalam abstrak, kode dalam `lstcode`, dan nomor halaman
- _Citation Style_: APA 6th (dibantu dengan BibTeX dan `apacite`)

### _Lembar Jawaban, Buku Tugas, dan Makalah_

- Ukuran Kertas: A4
- Ukuran Margin: 3 cm semua sisi (kiri, bawah, kanan, atas)
- Ukuran _Indent_: 1,27 cm
- _Font & Typeface_:
  - _Serif_/Utama: Times New Roman
  - _Sans Serif_: Latin Modern Sans
  - _Monospace_: Latin Modern Mono
  - Matematika: XITS Math (menyerupai Times atau Times New Roman)
- _Line Spacing_:
  - 1,0 untuk halaman sampul, _heading_, keterangan gambar/tabel/kode, sumber gambar/tabel/kode, catatan/_footnote_ tabel
  - 1,5 untuk keseluruhan isi tulisan
- Ukuran _Font_:
  - ≈20 pt untuk judul Lembar Jawaban Diskusi Tutorial
  - ≈17-12 pt untuk _heading_. Batas ukuran dapat menurun menjadi ≈14-12 pt jika memakai pengaturan `seccompact`
  - 12 pt sebagai ukuran tulisan utama di seluruh isi dokumen
  - 11 pt untuk keterangan gambar/tabel/kode, sumber gambar/tabel/kode, dan _footnote_ tabel
  - 10 pt untuk kata kunci dalam abstrak, kode dalam `lstcode`, dan nomor halaman
- _Citation Style_: APA 6th (dibantu dengan BibTeX dan `apacite`)

### _Makalah Lanjutan (Skripsi)_

- Ukuran Kertas: A4
- Ukuran Margin: kiri 4 cm, bawah 3 cm, kanan 3 cm, atas 3 cm
- Ukuran _Indent_: 1,27 cm
- _Font & Typeface_:
  - _Serif_/Utama: Times New Roman
  - _Sans Serif_: Latin Modern Sans
  - _Monospace_: Latin Modern Mono
  - Matematika: XITS Math (menyerupai Times atau Times New Roman)
- _Line Spacing_:
  - 1,0 untuk halaman sampul, _heading_, keterangan gambar/tabel/kode, sumber gambar/tabel/kode, catatan/_footnote_ tabel
  - 1,5 untuk keseluruhan isi tulisan
- Ukuran _Font_:
  - ≈20 pt untuk judul Lembar Jawaban Diskusi Tutorial
  - ≈17-12 pt untuk _heading_. Batas ukuran dapat menurun menjadi ≈14-12 pt jika memakai pengaturan `seccompact`
  - 12 pt sebagai ukuran tulisan utama di seluruh isi dokumen
  - 11 pt untuk keterangan gambar/tabel/kode, sumber gambar/tabel/kode, dan _footnote_ tabel
  - 10 pt untuk kata kunci dalam abstrak, kode dalam `lstcode`, dan nomor halaman
- _Citation Style_: APA 6th (dibantu dengan BibTeX dan `apacite`)


## _Package_ yang Digunakan

### _Selalu Dipakai_
 
| _Package_ | Keterangan | Sumber |
|---|---|---|
| `geometry` | Mengatur tata letak halaman (_margin_, _paper size_, dsb.). | [CTAN](https://www.ctan.org/pkg/geometry) |
| `pdflscape` | Mendukung halaman berorientasi _landscape_ dalam dokumen _portrait_. | [CTAN](https://www.ctan.org/pkg/pdflscape) |
| `hyperref` | Membuat _hyperlink_ dalam dokumen (_TOC_, referensi, _URL_). | [CTAN](https://www.ctan.org/pkg/hyperref) |
| `babel` | Penyesuaian bahasa dalam dokumen LaTeX. | [CTAN](https://www.ctan.org/pkg/babel) |
| `graphicx` | Menyertakan gambar dalam berbagai format (`jpg`, `png`, `pdf`). | [CTAN](https://www.ctan.org/pkg/graphicx) |
| `xcolor` | Menyediakan fungsi untuk menggunakan warna dalam dokumen. | [CTAN](https://www.ctan.org/pkg/xcolor) |
| `adjustbox` | Mengatur posisi/perataan gambar (dipakai dengan opsi `export`). | [CTAN](https://www.ctan.org/pkg/adjustbox) |
| `amsmath` | Kumpulan alat untuk penulisan persamaan matematika. | [CTAN](https://www.ctan.org/pkg/amsmath) |
| `amsthm` | Menyediakan lingkungan untuk teorema, definisi, dan sejenisnya. | [CTAN](https://www.ctan.org/pkg/amsthm) |
| `amssymb` | Koleksi simbol matematika tambahan. | [CTAN](https://www.ctan.org/pkg/amssymb) |
| `xfrac` | Membuat pecahan diagonal. | [CTAN](https://www.ctan.org/pkg/xfrac) |
| `multirow` | Menggabungkan beberapa baris dalam satu sel tabel. | [CTAN](https://www.ctan.org/pkg/multirow) |
| `tabularray` | Cara modern dan fleksibel untuk membuat tabel yang kompleks. | [CTAN](https://www.ctan.org/pkg/tabularray) |
| `codehigh` | Pewarnaan sintaks kode dan penyediaan `\fakeverb` untuk digunakan di dalam tabel `tabularray`. | [CTAN](https://www.ctan.org/pkg/codehigh) |
| `titlesec` | Mengatur _format_ judul bagian (_chapter, section, subsection_) dengan lebih detail. | [CTAN](https://www.ctan.org/pkg/titlesec) |
| `titletoc` | Menyesuaikan tampilan entri pada Daftar Isi. | [CTAN](https://www.ctan.org/pkg/titletoc) |
| `fancyhdr` | Membuat _header_ dan _footer_ yang _customizable_. | [CTAN](https://www.ctan.org/pkg/fancyhdr) |
| `lastpage` | Mengetahui nomor halaman terakhir dari dokumen. | [CTAN](https://www.ctan.org/pkg/lastpage) |
| `setspace` | Mengatur spasi baris teks (_single_, _double_, 1,5). | [CTAN](https://www.ctan.org/pkg/setspace) |
| `enumitem` | Mengontrol tata letak _item_ dalam daftar (`itemize`, `enumerate`). | [CTAN](https://www.ctan.org/pkg/enumitem) |
| `parskip` | Menambah spasi antar-paragraf, menghilangkan _indent_ bawaan LaTeX. | [CTAN](https://www.ctan.org/pkg/parskip) |
| `caption` | Menyesuaikan tampilan _caption_ gambar dan tabel (opsi `font=small`). | [CTAN](https://www.ctan.org/pkg/caption) |
| `float` | Mengontrol penempatan objek _float_ (gambar, tabel) dengan lebih presisi. | [CTAN](https://www.ctan.org/pkg/float) |
| `apacite` | Gaya sitasi dan daftar pustaka APA (bawaan _template_). | [CTAN](https://www.ctan.org/pkg/apacite) |
 
> [!NOTE]
> `apacite` adalah gaya selingkung referensi bawaan. _File_ `main.tex` juga menyediakan pilihan untuk gaya selingkung referensi IEEE (`cite` + `\bibliographystyle{ieeetr}`) yang nonaktif secara bawaan. Anda tinggal tukar saja bagian mana yang di-_comment_ jika ingin mengganti gaya sitasinya.
 
### _Opsional (Nonaktif Bawaan)_
 
_Package_ berikut sudah di-_comment_ di _file_ `main.tex` sejak awal agar tidak memberatkan _template_. Anda tinggal hilangkan _comment_-nya (tanda persen di depan) untuk mengaktifkan fitur yang dibutuhkan.
 
| _Package_ | Fitur yang Aktif (dari _Package_ dan _Template_) | Sumber |
|---|---|---|
| `listings` | Sisipan kode program (_environment_ `lstlisting`, `lstcode`; perintah `lstinline`, `inlinesnippet`). | [CTAN](https://www.ctan.org/pkg/listings) |
| `tcolorbox` | Kotak teks (`blockquote`, `textbox`, `theorembox`, `lemmabox`, `definitionbox`, `example`, dan `lstcode`). | [CTAN](https://www.ctan.org/pkg/tcolorbox) |
| `glossaries-extra` | Glosarium/daftar istilah. | [CTAN](https://www.ctan.org/pkg/glossaries-extra) |

<details>
<summary>Tampilkan kode</summary>

```latex
%===========================================%
%     Package yang Aman untuk Dimatikan     %
%===========================================%

% --- Sisipan Kode Program [On/Off] ---
%
%     Environment yang terpengaruh:
%     - lstlisting --- Kode program berbentuk blok (codeblock)
%     - lstcode -----┐ lstlisting yang terintegrasi tcolorbox
%     - lstcodecap --┘
%
%     Perintah yang terpengaruh:
%     - lstinline --- Kode sebaris
%     - inlinesnippet --- Kode sebaris berwarna seperti
%                         markdown
%
%\usepackage{listings}

% --- Text Box [On/Off] ---
%
%     Environment yang terpengaruh:
%     - lstcode ------┐ lstlisting yang terintegrasi tcolorbox
%     - lstcodecap ---┘
%     - blockquote ---┐ Kutipan bergaris vertikal di kiri
%     - indentbquote -┘
%     - textbox --- Kotak teks
%     - theorembox ---┐ Kotak teorema
%     - lemmabox      |
%     - definitionbox |
%     - example ------┘
%
%\usepackage[most]{tcolorbox}

% --- Glosarium [On/Off] ---
%\usepackage[automake, numberedsection=false, nopostdot, nonumberlist]{glossaries-extra}

%-------------------------------------------%
```
</details>

### _Dipakai Tergantung Jenis Mesinnya (PDFLaTeX & LuaLaTeX)_
 
Pilihan huruf (`mainfont`, `sansfont`, `monofont`) dimuat lewat _package_ yang berbeda tergantung mesin kompilasi yang Anda pakai. Panduan lengkap tentang tiap pilihan huruf ada di halaman [Penyetelan Dasar _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Penyetelan-Dasar-Template).
 
#### Untuk `pdflatex`
 
`fontenc` (dengan `T1`) selalu dimuat, lalu salah satu _package_ berikut dipilih otomatis sesuai opsi `mainfont`/`sansfont`/`monofont` yang Anda tulis di _document class_.
 
**Huruf Utama & Matematika** --- `mainfont`
 
| Nilai `mainfont` | _Package_ yang Dimuat |
|---|---|
| `times` | `newtxtext` + `newtxmath` |
| `tex-gyre-termes` | `tgtermes` + `newtxmath` |
| `xits` | `newtxtext` + `newtxmath` (pengganti) |
| `garamond` | `ebgaramond` + `newtxmath` |
| `libertinus` | `libertine` + `libertinust1math` |
| _(kosong)_ | `lmodern` |
 
**Huruf _Sans Serif_** --- `sansfont`
 
| Nilai `sansfont` | _Package_ yang Dimuat |
|---|---|
| `aptos` | `sourcesanspro` (pengganti) |
| `calibri` | `carlito` (pengganti) |
| `alegreya` | `AlegreyaSans` |
| `noto` | `noto-sans` |
| _(kosong)_ | Tidak ada _package_ tambahan |
 
**Huruf _Monospace_** --- `monofont`
 
| Nilai `monofont` | _Package_ yang Dimuat |
|---|---|
| `courier-new` | `courier` (pengganti) |
| `consolas` | `inconsolata` (pengganti) |
| `cascadia` | `cascadia-code` |
| `fira` | `FiraMono` |
| `jetbrains` | `beramono` (pengganti) |
| _(kosong)_ | Tidak ada _package_ tambahan |
 
> [!NOTE]
> Beberapa huruf digantikan dengan _package_ yang paling mendekati saat memakai `pdflatex` (misalnya `times`/`xits` sama-sama jatuh ke New TX, `aptos` ke Source Sans Pro, `calibri` ke Carlito, `consolas` ke Inconsolata, `jetbrains` ke Bera Mono), sesuai tabel padanan yang lebih lengkap di halaman [Penyetelan Dasar _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Penyetelan-Dasar-Template).
 
#### Untuk `xelatex`/`lualatex`
 
| _Package_ | Keterangan | Sumber |
|---|---|---|
| `fontspec` | Pembaca _font_ terinstal agar bisa memakai huruf sistem (`.otf`/`.ttf`) langsung lewat nama hurufnya. | [CTAN](https://www.ctan.org/pkg/fontspec) |
| `unicode-math` | Menggunakan _font Unicode_ untuk matematika. | [CTAN](https://www.ctan.org/pkg/unicode-math) |
 
> [!TIP]
> Berbeda dari `pdflatex`, huruf yang dipilih di `xelatex`/`lualatex` (Times New Roman, XITS Math, EB Garamond, Aptos, Cascadia Code, dsb.) dimuat langsung sebagai huruf sistem (terinstal) lewat `\setmainfont`, `\setmathfont`, `\setsansfont`, dan `\setmonofont` dan tidak memakai _package_ CTAN terpisah seperti pada `pdflatex`. Karena itu, kualitas dan ketersediaan hurufnya bergantung pada apakah huruf tersebut sudah terpasang di komputer Anda. Panduan pemasangan huruf yang belum tersedia secara bawaan (seperti Aptos dan JetBrains Mono) ada di halaman [Penyetelan Dasar _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Penyetelan-Dasar-Template).



<br><br><br><br>
<h1 align="center">Penyetelan dan Pengaktifan Bagian Dokumen <i>Template</i></h1>
<img src="https://github.com/user-attachments/assets/e7cc08a5-a2f3-49ec-9605-80e0aa970bba" />

_Template_ versi 2 memiliki beberapa fitur tambahan yang dapat Anda setel dengan mudah sesuai keperluan, di antaranya:

- Jenis penomoran _heading_ (_alphanumeric_, _multilevel_, dll.)
- Kapitalisasi _heading_ tingkat pertama (huruf besar semua atau tidak)
- Batas ukuran huruf _heading_ (normal 17-12 pt atau _compact_ 14-12 pt)
- Jenis huruf _heading_ (biasa saja atau pakai _sans_ untuk menonjolkan betapa terpisahnya dari narasi)
- Nama label di Daftar Gambar, Daftar Tabel, Daftar Kode, dan Daftar Lampiran (nomor saja atau dengan tambahan "Gambar/Tabel/Kode/Lampiran" sebelum nomor)
- Pilihan _font/typeface_ utama & matematika (TNR, TeX Gyre Termes, XITS, EB Garamond, Libertinus, LMR)
- Pilihan _font/typeface_ _sans_ (LMS, Alegreya, Noto, Calibri, Aptos)
- Pilihan _font/typeface_ _mono_ (LMM, Cascadia, Consolas, JetBrains, Fira)
- Jarak _indent_ (bisa diatur sendiri)
- Jenis huruf untuk _link_ URL (tetap _monospace_ seperti yang disarankan atau roman)
- _Microtype_
- _Daftar Lampiran_ untuk menampung lampiran alih-alih ada di Daftar Isi
- Format judul lampiran (sebaris atau dua baris)
- Format penomoran lampiran (ABCDE atau 12345)
- Format nomor halaman lampiran (lanjutkan, mulai dari 1, romawi kecil, atau halaman per lampiran)

Pengaturan di atas dapat Anda lakukan dengan membaca panduan [Penyetelan Dasar _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Penyetelan-Dasar-Template).

## Daftar Isi

Daftar isi sudah langsung digunakan pada _template_ Makalah, Artikel Ilmiah, dan Makalah Lanjutan (Skripsi). Namun, Daftar Isi tidak dimunculkan pada _template_ Lembar Jawaban dan Buku Tugas.

Untuk memunculkan Daftar Isi, hilangkan _comment_ (tanda persen yang menghalangi di depan) pada bagian `\tableofcontents` di _file_ `main.tex`. Bagian tersebut berada di bawah `\begin{document}`.

```latex
% Daftar Isi
\tableofcontents
```

## Daftar Gambar, Daftar Tabel, Daftar Kode

Daftar sisipan langsung digunakan hanya pada _template_ Makalah Lanjutan (Skripsi). Daftar sisipan dapat dimunculkan pada _template_ Makalah. Daftar sisipan dapat dipakai pula untuk _template_ Lembar Jawaban dan Buku Tugas jika sisipan gambar, tabel, atau kode ada 5 atau lebih. Daftar sisipan kurang disarankan untuk Artikel Ilmiah.

Daftar Gambar dan Tabel dapat dimunculkan dengan menghilangkan _comment_ (tanda persen yang menghalangi di depan) pada bagian `\listoffigures` dan `\listoftables` di `main.tex`---boleh salah satu atau keduanya sesuai keperluan. Kodenya sudah dijajarkan dan berada setelah Daftar Isi `\tableofcontents`

```latex
% Daftar Gambar
\listoffigures
    
% Daftar Tabel
\listoftables
    
% Daftar Kode/Listings
%\lstlistoflistings
```

> [!IMPORTANT]
> Khusus Daftar Kode, Anda harus memuat _package_ `listings` terlebih dulu. Buka _file_ `main.tex`, temukan kode bagian ini dan muat _package_-nya dengan membuang _comment_ `\usepackage{listings}` menjadi seperti ini:
>
> ```latex
> %===========================================%
> %     Package yang Aman untuk Dimatikan     %
> %===========================================%
> 
> % --- Sisipan Kode Program [On/Off] ---
> %
> %     Environment yang terpengaruh:
> %     - lstlisting --- Kode program berbentuk blok (codeblock)
> %     - lstcode --- lstlisting yang terintegrasi tcolorbox
> %
> %     Perintah yang terpengaruh:
> %     - lstinline --- Kode sebaris
> %     - inlinesnippet --- Kode sebaris berwarna seperti
> %                         markdown
> %
> \usepackage{listings}
> ```
> 
> Setelahnya Daftar Kode baru bisa dimunculkan.
>
> ```latex
> % Daftar Kode/Listings
> \lstlistoflistings
> ```

## Ragam Konfigurasi Bab Makalah

| Jenis                     | Jumlah Bab | Daftar Bab                                           |
|:--------------------------|:----------:|:-----------------------------------------------------|
| Makalah Sederhana         | 3 | Pendahuluan, Pembahasan, Penutup                              |
| Makalah Analitis          | 4 | Pendahuluan, Kajian Pustaka/Kajian Teori, Pembahasan, Penutup |
| Makalah Penelitian Biasa  | 4 | Pendahuluan, Metode, Temuan/Pembahasan, Penutup               |
| Makalah Penelitian Formal | 5 | Pendahuluan, Kajian Pustaka, Metode, Pembahasan, Penutup      |

> [!NOTE]
> Konfigurasi 5 bab pada template Makalah ini berbeda dari template Makalah Lanjutan (Skripsi). Makalah Lanjutan dilengkapi rangkaian halaman peresmian (lembar pengesahan, lembar pernyataan, abstrak bermetadata, dsb.) yang tidak dimiliki Makalah biasa, serta halaman sampulnya dirancang untuk bisa menyesuaikan gaya selingkung Universitas Terbuka dan gaya selingkung standar bila digunakan sebagai basis oleh institusi lain. Template Makalah dibuat untuk kebutuhan tugas yang lebih umum.

_Template_ makalah ini menggunakan 4 bab dengan jenis Makalah Analitis, yang lumrah digunakan sebagai syarat penuntasan tugas mata kuliah wajib umum karena mengandalkan teori tambahan. _Template_ makalah juga menyediakan _file_ tambahan untuk bab Metode jika sewaktu-waktu dibutuhkan, baik untuk ditukarkan dengan Kajian Teori/Kajian Pustaka maupun dipakai bersamaan.

Aturlah bab-bab mana saja yang ingin Anda gunakan. Pengaturan bab ini berada di _file_ `main.tex`.  Hilangkan _comment_ (tanda persen yang menghalangi di depan) pada `\include` bab yang ingin dimunculkan. Berikan _comment_ (tanda persen di depan) kepada `\include` bab yang tidak ingin dipakai.

> 3 Bab
>
> ```latex
> \include{section/pendahuluan.tex}
> %\include{section/kajian-teori.tex}
> %\include{section/metode.tex}
> \include{section/pembahasan.tex}
> \include{section/penutup.tex}
> ```

> 4 Bab dengan Kajian Teori/Kajian Pustaka
>
> ```latex
> \include{section/pendahuluan.tex}
> \include{section/kajian-teori.tex}
> %\include{section/metode.tex}
> \include{section/pembahasan.tex}
> \include{section/penutup.tex}
> ```

> 4 Bab dengan Metode
>
> ```latex
> \include{section/pendahuluan.tex}
> %\include{section/kajian-teori.tex}
> \include{section/metode.tex}
> \include{section/pembahasan.tex}
> \include{section/penutup.tex}
> ```

> 5 Bab
>
> ```latex
> \include{section/pendahuluan.tex}
> \include{section/kajian-teori.tex}
> \include{section/metode.tex}
> \include{section/pembahasan.tex}
> \include{section/penutup.tex}
> ```

## Ucapan Terima Kasih

Ucapan terima kasih ditujukan sebagai bentuk transparansi akademik, etika, dan apresiasi atas bantuan yang Anda terima selama proses penyusunan karya tulis. Ucapan terima kasih tidak hanya dibatasi pada bantuan teknis laboratorium atau pengumpulan data lapangan saja. Anda boleh berterima kasih atas bantuan non-penelitian, asalkan bantuan tersebut berdampak langsung pada penyelesaian makalah Anda.

Ucapan terima kasih akan muncul sebagai bagian tersendiri setelah bagian akhir artikel atau bab tersendiri setelah bab akhir makalah. Untuk memunculkannya, hilangkan _comment_ (tanda persen yang menghalangi di depan) pada bagian `\input{section/ucapan-terima-kasih.tex}` atau `\include{section/ucapan-terima-kasih.tex}`.

Makalah dan Makalah Lanjutan (Skripsi)

```latex
\include{section/ucapan-terima-kasih.tex}
```

Artikel

```latex
\input{section/ucapan-terima-kasih.tex}
```

Setelahnya, Anda bisa menuliskan isi ucapan terima kasih di _file_ `ucapan-terima-kasih.tex` (`section/ucapan-terima-kasih.tex`).

## Lampiran

Lampiran berfungsi untuk memuat data atau dokumen pendukung yang terlalu besar atau rinci jika dimasukkan ke dalam teks utama, sehingga pembahasan di dokumen isinya tetap padat dan mudah dibaca. Hal yang dilampirkan biasanya data mentah, instrumen penelitian, perizinan dan bukti, dokumentasi kegiatan, dan mungkin biodata penulis.

Lampiran langsung digunakan pada _template_ Makalah Lanjutan (Skripsi). Lampiran dapat ditampilkan dengan menghapus _comment_ atau disembunyikan dengan memberi _comment_ pada bagian `\input{section/lampiran.tex}` atau `\include{section/lampiran.tex}` di _file_ `main.tex`.

Buku Tugas, Makalah, dan Makalah Lanjutan (Skripsi)

```latex
\include{section/lampiran.tex}
```

Artikel dan Lembar Jawaban

```latex
\input{section/lampiran.tex}
```

Untuk mengisi lampiran, isilah di dalam _file_ `lampiran.tex` (`section/lampiran.tex`).

## Glosarium

Glosarium berfungsi sebagai daftar istilah khusus atau asing beserta artinya untuk memudahkan pembaca memahami makna kata-kata teknis yang digunakan, kira-kira seperti kamus yang sudah menyediakan artinya.

Glosarium dapat digunakan dengan memuat _package_ `glossaries-extra`. Bukalah `main.tex`, temukan bagian kode ini, lalu hilangkan _comment_-nya.

```latex
% --- Glosarium [On/Off] ---
\usepackage[automake, numberedsection=false, nopostdot, nonumberlist]{glossaries-extra}
```

## _Compile Mark_

> _Compile mark_ **tidak digunakan** dalam setelan bawaan _template_-nya.

_Compile mark_ hanyalah sebuah tanda berupa tulisan `Di-compile dengan LaTeX pada <TANGGAL>` di bagian paling bawah pada halaman Daftar Pustaka/Referensi. Setelan ini ada di `main.tex` pada bagian dalam _environment_ `document`.

```latex
\begin{document}

    ...

    % Compile Mark
    %\vfill
    %{\footnotesize\noindent Di-\textit{compile} dengan \LaTeX\ pada \tanggalLengkap}
```

Untuk memunculkan _compile mark_-nya, buanglah tanda `%` di bagian tersebut sehingga kodenya menjadi seperti ini.

```latex
% Compile Mark
\vfill
{\footnotesize\noindent Di-\textit{compile} dengan \LaTeX\ pada \tanggalLengkap}
```



<h1 align="center">Cara Penggunaan</h1>
<img src="https://github.com/user-attachments/assets/d7c36772-1f48-42e6-b410-c3dc7f7bb354" />

## Mengisi Informasi Penting sebagai Variabel di `variable.tex`

Isilah data-data penting yang dibutuhkan di dalam _file_ `variable.tex`. Isi variabel yang tersedia di antaranya seperti ini.

```latex
%===============================%
%     IDENTITAS KARYA TULIS     %
%===============================%

% --- Judul ---
%
% Gunakan \judul di bawah ini untuk mengganti judul seperti:
%  - Lembar Jawaban Tutorial Online
%  - Tugas Tutorial Online 1
% Menjadi judul apa pun yang Anda inginkan
%
\newcommand{\judul}{Judul Tulisan Anda yang Disarankan Tidak Terlalu Panjang, Maksimal 20 Kata Saja}
\newcommand{\judulENG}{Title of Your Bachelor's Thesis Should Not Be Too Long, Maximum 20 Words Only}
\newcommand{\judulSebaris}{\begingroup\def\\{ }\judul\endgroup}

% --- Keterangan Maksud atau Tujuan Penulisan Karya Tulis ---
%
% Gunakan \keteranganTujuanKarya di bawah ini untuk menulis 
% pernyataan tujuan dari tulisan yang Anda susun ini.
%
% [Contoh] "Diajukan sebagai salah satu syarat untuk memperoleh
%          gelar Sarjana Sains pada Program Studi ..."
%
\newcommand{\tujuanKarya}{Diajukan sebagai salah satu syarat untuk memperoleh gelar \gelarHarapan.}

% --- Email Korespondensi ---
%
% Umumnya menggunakan NIM@ecampus. Anda dapat
% menggantinya dengan e-mail lain jika dibolehkan.
%
\newcommand{\emailKorespondensi}{\nimMahasiswa @ecampus.ut.ac.id}

% --- Tanggal dan Tahun ---
%
% Gunakan \today untuk tanggal lengkap saat ini.
% Gunakan \the\year untuk tahun ini.
%
\newcommand{\tanggalLengkap}{\today}
\newcommand{\tahun}{\the\year}

% --- Tempat dan Tanggal Lengkap ---
\newcommand{\tempatTanggal}{\daerahMahasiswa, \tanggalLengkap}



%=============================%
%     IDENTITAS MAHASISWA     %
%=============================%===============================%
% Keterangan Fungsi Variabel
% [Kosong]  : Semua
% <-- ENG   : Dokumen Berbahasa Inggris
% <-- LJM   : Lembar Jawaban
% <-- BT    : Buku Tugas
% <-- KTI   : Karya Tulis Ilmiah Sendiri
% <-- KTIDB : Karya Tulis Ilmiah dengan Bimbingan Tutor/Dosen
%=============================================================%

% --- Nama & Nomor Induk ---
\newcommand{\namaMahasiswa}{Yoeru Sandaru}
\newcommand{\nimMahasiswa}{081298765432}

% --- Gelar Akademik yang Ingin Disandang ---
\newcommand{\gelarHarapan}{Sarjana Sains Data} % <-- KTIDB

% --- Program Studi ---
\newcommand{\prodi}{Sains Data}
\newcommand{\prodiENG}{Data Science} % <-- ENG

% --- Fakultas ---
\newcommand{\fakultas}{Sains dan Teknologi}
\newcommand{\fakultasENG}{Science and Technology} % <-- ENG

% --- Daerah ---
\newcommand{\daerahMahasiswa}{Medan}
\newcommand{\daerahKampus}{Medan}
\newcommand{\negaraMahasiswa}{Indonesia} % <-- KTIDB

% --- Perguruan Tinggi ---
\newcommand{\kampus}{Universitas Terbuka}
\newcommand{\kampusENG}{Indonesia Open University} % <-- ENG



%===============================%
%     IDENTITAS TUTOR/DOSEN     %
%===============================%=============================%
% Keterangan Fungsi Variabel
% [Kosong]  : Semua
% <-- ENG   : Dokumen Berbahasa Inggris
% <-- LJM   : Lembar Jawaban
% <-- BT    : Buku Tugas
% <-- KTI   : Karya Tulis Ilmiah Sendiri
% <-- KTIDB : Karya Tulis Ilmiah dengan Bimbingan Tutor/Dosen
%=============================================================%

% --- Nama & Nomor Induk ---
\newcommand{\namaPembimbing}{Revo Wibowo, S.Pd., M.Pd., M.Sc.}
\newcommand{\namaPembimbingPolos}{Revo Wibowo}
\newcommand{\nipPembimbing}{012345678} % <-- KTIDB

% --- Program Studi ---
\newcommand{\prodiPembimbing}{Sains Data} % <-- KTIDB

% --- Fakultas ---
\newcommand{\fakultasPembimbing}{Sains dan Teknologi} % <-- KTIDB

% --- Daerah ---
\newcommand{\daerahPembimbing}{Medan} % <-- KTIDB
\newcommand{\negaraPembimbing}{Indonesia} % <-- KTIDB

% --- Perguruan Tinggi ---
\newcommand{\kampusPembimbing}{Universitas Terbuka} % <-- KTIDB
```

> Format perintahnya adalah seperti ini.
> ```tex
> \newcommand{<NAMA VARIABEL>}{<ISIAN VARIABEL>}
> ```
> 
> Anda hanya perlu fokus mengisi di bagian `<ISIAN VARIABEL>`.
> 
> Pada sebagian isian variabel juga terdapat perintah seperti ini.
> 
> - `\today` untuk memunculkan tanggal hari ini (berdasarkan setelan waktu komputer Anda)
> - `\the\year` untuk memunculkan tahun ini (berdasarkan setelan waktu komputer Anda)

Gantilah isian variabelnya sesuai dengan data Anda dan keperluan Anda, dimulai dari judul karya tulis, mata kuliah, sesi, tugas, tutor, hingga informasi mahasiswa (Anda) sendiri.

> [!TIP]
> Pada _template_ Artikel Ilmiah, ada salah satu variabel yang memuat _email_ mahasiswa seperti ini
> 
> ```tex
> \newcommand{\emailKorespondensi}{\niMahasiswa @ecampus.ut.ac.id} % Email E-Campus sesuai NIM
> ```
> 
> Isian bawaan di atas akan memakai akun _e-campus_ berdasarkan Nomor Induk Mahasiswa. Jika Anda memiliki _e-mail_ pribadi ataupun spesial, Anda dapat menggantinya menjadi seperti contoh ini.
>
> ```tex
> \newcommand{\emailKorespondensi}{sandaruyoe13@gmail.com}
> ```
>
> ```tex
> \newcommand{\emailKorespondensi}{yoe@ecampus.ut.ac.id}
> ```


## Mulai Menulis di _File_ `.tex` dalam _Folder_ `section`

<details>
<summary>Lembar Jawaban</summary>

### _Lembar Jawaban_

#### Soal

Tulislah soal di dalam _file_ `soal.tex` (`section/soal.tex`) setelah _heading 1_ `\section{Soal}`.

```latex
% --- Soal ---
%
%     Perintah \Soal digunakan agar dapat diterjemah 
%     saat mengganti bahasa ke Bahasa Indonesia atau 
%     Bahasa Inggris
%
%     \Soal
%     Soal <--> Questions
%
\section{\Soal}

%======================================================%
%                  TULIS SOAL DI SINI                  %
%                                                      %
%          Mulailah menulis dari \subsection           %
%      \subsection > \subsubsection > \paragraph       %
%      > \subparagraph                                 %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis dari sini.
```

#### Jawaban

Tulislah jawaban Anda di dalam _file_ `jawaban.tex` (`section/jawaban.tex`) setelah _heading 1_ `\section{Jawaban}`.

```latex
% --- Jawaban ---
%
%     Perintah \Jawaban digunakan agar dapat diterjemah 
%     saat mengganti bahasa ke Bahasa Indonesia atau 
%     Bahasa Inggris
%
%     \Jawaban
%     Jawaban <--> Answers
%
\section{\Jawaban}

%=========================================================%
%                  TULIS JAWABAN DI SINI                  %
%                                                         %
%            Mulailah menulis dari \subsection            %
%        \subsection > \subsubsection > \paragraph        %
%        > \subparagraph                                  %
%                                                         %
% Jangan Lupa untuk Menghapus Contoh Jawaban di Bawah Ini %
%=========================================================%

Tulis dari sini.
```

#### Lampiran

Jika ingin memakai Lampiran, bacalah panduan [pengaktifan bagian Lampiran](#lampiran) dan ikuti langkah-langkahnya.

</details>

<details>
<summary>Buku Tugas</summary>

### _Buku Tugas_

#### Soal

Tulis soalnya di dalam _file_ `soal.tex` (`section/soal.tex`) setelah _heading 1_ `\chapter{Soal}`.

```latex
% --- Soal ---
%
%     Perintah \Soal digunakan agar dapat diterjemah 
%     saat mengganti bahasa ke Bahasa Indonesia atau 
%     Bahasa Inggris
%
%     \Soal
%     Soal <--> Questions
%
\chapter{\Soal}

%======================================================%
%                  TULIS SOAL DI SINI                  %
%                                                      %
%            Mulailah menulis dari \section            %
%      \section > \subsection > \subsubsection         %
%      > \paragraph > \subparagraph                    %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis dari sini.
```

#### Jawaban

Tulis jawaban Anda di dalam _file_ `jawaban.tex` (`section/jawaban.tex`) setelah _heading 1_ `\chapter{Jawaban}`.

```latex
% --- Soal ---
%
%     Perintah \Soal digunakan agar dapat diterjemah 
%     saat mengganti bahasa ke Bahasa Indonesia atau 
%     Bahasa Inggris
%
%     \Soal
%     Soal <--> Questions
%
\chapter{\Soal}

%======================================================%
%                  TULIS SOAL DI SINI                  %
%                                                      %
%            Mulailah menulis dari \section            %
%      \section > \subsection > \subsubsection         %
%      > \paragraph > \subparagraph                    %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis dari sini.
```

#### Lampiran

Jika ingin memakai Lampiran, silakan baca panduan [pengaktifan bagian Lampiran](#lampiran) dan ikuti langkah-langkahnya.

</details>

<details>
<summary>Makalah</summary>

### _Makalah_

#### Kata Pengantar

Terdapat contoh isi kata pengantar dalam _file_ `kata-pengantar.tex` (`section/kata-pengantar.tex`). Disarankan Anda menggantinya dengan bahasa dan ungkapan Anda sendiri.

```latex
% --- Kata Pengantar ---
%
%     Kata Pengantar <--> Preface
%
\chapter*{\KataPengantar}
\addcontentsline{toc}{chapter}{\KataPengantar}

%=========================================================%
%               TULIS KATA PENGANTAR DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%                                                         %
% [TIP] Sebaiknya jangan dibiasakan menulis gelar atau    %
% jabatan dari nama orang yang dicantumkan di Kata        %
% Pengantar. Penulisan yang tanpa mengurangi rasa hormat  %
% adalah dengan menyebutkan perannya.                     %
%                                                         %
% Contohnya "Gustin Galunggung, selaku profesor yang      %
% mengampu mata kuliah ... dan memberi bimbingan ..."     %
%=========================================================%

Tulis isi kata pengantar di sini.

% --- Tempat, Tanggal, dan Penulis ---
\vfill
\hfill\begin{tabular}{@{}c@{}} 
    \daerahMahasiswa, \tanggalLengkap \vspace{.2cm} \\
    \vspace*{2.1cm} \\ % <-- Setinggi Meterai Rp10.000
    \namaMahasiswa
\end{tabular}
\vfill
```

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/1546f3ef-29bf-40ff-93ca-3398fff61168" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2664c121-d79f-4183-b679-d5fb326188b3" />
> <img width="16" />
> </picture>
> Caution
>
> Jangan mengubah atau menghapus kode bagian ini karena digunakan untuk memunculkan daerah, tanggal, dan nama di akhir.
>
> ```latex
> % --- Tempat, Tanggal, dan Penulis ---
> \vfill
> \hfill\begin{tabular}{@{}c@{}} 
>     \daerahMahasiswa, \tanggalLengkap \vspace{.2cm} \\
>     \vspace*{2.1cm} \\ % <-- Setinggi Meterai Rp10.000
>     \namaMahasiswa
> \end{tabular}
> \vfill
> ```

#### Pendahuluan

Isilah pendahuluan dalam _file_ `pendahuluan.tex` (`section/pendahuluan`). Di dalamnya sudah disiapkan tiga subbab `\section` ini:

- Latar Belakang (`\section{Latar Belakang}`)
- Rumusan Masalah (`\section{Rumusan Masalah}`)
- Tujuan (`\section{Tujuan}`)

Anda bisa mengganti nama subbab dalam `\section` tersebut atau menambah subbab lain (misalnya Manfaat) dengan membuat `\section` baru.

```latex
% --- Pendahuluan ---
%
%     Pendahuluan <--> Introduction
%
\chapter{Pendahuluan}

%=========================================================%
%              TULIS ISI PENDAHULUAN DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

\section{Latar Belakang}

Tulis isi latar belakang di sini.

\section{Rumusan Masalah}

Tulis isi rumusan masalah di sini.

\section{Tujuan}

Tulis tujuan penulisan makalah di sini.
```

#### Kajian Teori, Kajian Pustaka, atau Landasan Teori

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
>
> Bab ini termasuk dalam pilihan [ragam konfigurasi bab makalah](#Ragam-Konfigurasi-Bab-Makalah). Isilah _file_ bab ini jika Anda sudah menggunakannya. Abaikan _file_ bab ini jika Anda tidak menggunakannya.

Tulislah isi kajian teori, kajian pustaka, atau landasan teori di _file_ `kajian-teori.tex` (`section/kajian-teori.tex`).

```latex
% --- Kajian Teori, Kajian Pustaka, Metode, Kerangka Pikir ---
%
%     Pilihlah judul untuk Bab 2 sesuai kebutuhan
%
%     Kajian Teori <--> Theoretical Framework
%     Kajian Pustaka <--> Literature Review
%
%     Kerangka Pikir <--> Conceptual Framework,
%                         Theoretical and Conceptual Framework
%
%     Metode <--> Method
%     Metode Penelitian <--> Research Method
%     Metodologi <--> Methodology
%     Metodologi Penelitian <--> Research Methodology
%
\chapter{Kajian Teori}

%=========================================================%
%                TULIS KAJIAN TEORI DI SINI               %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

Tulis kajian teori, kajian pustaka, landasan teori, atau teori penguatnya dari sini.
```

Judul bab yang dipakai adalah Kajian Teori. Anda bisa mengganti nama subbabnya dengan mengubah nama `Kajian Teori` dari `\chapter{Kajian Teori}` dengan "Kajian Pustaka", "Landasan Teori", atau lainnya.

#### Metode

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
>
> Bab ini termasuk dalam pilihan [ragam konfigurasi bab makalah](#Ragam-Konfigurasi-Bab-Makalah). Isilah _file_ bab ini jika Anda sudah menggunakannya. Abaikan _file_ bab ini jika Anda tidak menggunakannya.

Isilah bab metode di _file_ `metode.tex` (`section/metode.tex`).

```latex
% --- Metode ---
%
%     Pilihlah judul sesuai kebutuhan
%
%     Metode <--> Method
%     Metode Penelitian <--> Research Method
%     Metodologi <--> Methodology
%     Metodologi Penelitian <--> Research Methodology
%
\chapter{Metode}

%=========================================================%
%                   TULIS METODE DI SINI                  %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

Tulis isi metode di sini.
```

#### Pembahasan

Tulislah isi bab pembahasan di _file_ `pembahasan.tex` (`section/pembahasan.tex`).

```latex
% --- Pembahasan ---
%
%     Pilihlah judul sesuai kebutuhan
%
%     Pembahasan <--> Discussion
%     Hasil dan Pembahasan <--> Results and Discussion
%     Hasil Temuan dan Pembahasan <--> Findings & Discussion
%
\chapter{Pembahasan}

%=========================================================%
%               TULIS ISI PEMBAHASAN DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

Tulis pembahasan dari sini.
```

Judul bab yang dipakai adalah Pembahasan. Anda bisa mengganti nama subbabnya dengan mengubah nama `Pembahasan` dari `\chapter{Pembahasan}` dengan "Hasil dan Pembahasan" atau "Hasil Temuan dan Pembahasan".

#### Penutup

Tulislah isi penutup di _file_ `penutup.tex` (`section/penutup.tex`). Dalamnya sudah disiapkan subbab `\section` Kesimpulan dan Saran. Anda bisa mengganti nama subjudul, menghapus, atau menambah sesuai keperluan.

```latex
% --- Penutup ---
%
%     Penutup <--> Closure
%
\chapter{Penutup}

%=========================================================%
%                  TULIS PENUTUP DI SINI                  %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

\section{Kesimpulan}

Tulis isi kesimpulan di sini.

\section{Saran}

Tulis sarannya di sini.
```

> Subbab Saran biasanya bersifat opsional (boleh ada atau tidak). Jika benar-benar tidak memerlukan subbab Saran, hapuslah subbab Kesimpulan (`\section{Kesimpulan}`) dan langsung tulis isi kesimpulannya di dalam bab.
>
> ```latex
> % --- Penutup ---
> %
> %     Penutup <--> Closure
> %
> \chapter{Penutup}
> 
> %=========================================================%
> %                  TULIS PENUTUP DI SINI                  %
> % Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
> %=========================================================%
> 
> Tulis penutup (kesimpulan) dari sini.
> ```

#### Ucapan Terima Kasih

Jika ingin menggunakan bab Ucapan Terima Kasih, bacalah panduan [pengaktifan bagian Ucapan Terima Kasih](#ucapan-terima-kasih) dan ikuti langkah-langkahnya.

#### Lampiran

Jika ingin memakai bab Lampiran, silakan baca panduan [pengaktifan bagian Lampiran](#lampiran) dan ikuti langkah-langkahnya.

</details>

<details>
<summary>Makalah Lanjutan (Skripsi)</summary>

### _Makalah Lanjutan (Skripsi)_

#### Abstrak Bermetadata Bahasa Indonesia

Abstrak bermetada Bahasa Indonesia berada di _file_ `abstrak-id.tex` (`section/abstrak-id.tex`). Di dalamnya sudah diberi tanda batas aman supaya Anda tidak kebablasan atau tak sengaja mengubah penataan Abstrak ber-metadata. Isilah satu paragraf abstrak di dalam `\newcommand{\abstrak}{%` dan kata kuncinya di dalam `\newcommand{\kataKunci}{%`.

```latex
\chapter*{Abstrak}
\addcontentsline{toc}{chapter}{Abstrak}

% --- Isi Teks Abstrak Bahasa Indonesia ---
%
%     Tulis isi teks abstrak Anda dengan maksimal 250 kata
%
\newcommand{\abstrak}{%
    Tulis abstrak Bahasa Indonesia di dalam sini.
}

% --- Kata Kunci ---
%
%     Maksimal 6 kata, diurutkan dari A sampai Z
%
\newcommand{\kataKunci}{%
    Tulis kata kunci di dalam sini.
}
%------------------------ BATAS AMAN ------------------------
```

#### Abstrak Bermetadata Bahasa Inggris

Abstrak bermetada Bahasa Inggris berada di _file_ `abstract-en.tex` (`section/abstract-en.tex`). Di dalamnya sudah ada tanda batas aman supaya Anda tidak kebablasan atau tak sengaja mengubah penataan Abstrak ber-metadata. Isilah satu paragraf abstrak di dalam `\newcommand{\abstrakENG}{%` dan kata kuncinya di dalam `\newcommand{\kataKunciENG}{%`.

```latex
\chapter*{\textit{Abstract}}
\addcontentsline{toc}{chapter}{\textit{Abstract}}

% --- Isi Teks Abstrak Bahasa Inggris ---
%
%     Tulis isi teks abstrak Anda dengan maksimal 250 kata
%
\newcommand{\abstrakENG}{%
    Tulis abstrak Bahasa Inggris di dalam sini.
}

% --- Kata Kunci ---
%
%     Maksimal 6 kata, diurutkan dari A sampai Z
%
\newcommand{\kataKunciENG}{%
    Tulis kata kunci di dalam sini.
}
%------------------------ BATAS AMAN ------------------------
```

#### Lembar Pernyataan (Persetujuan, Bebas Plagiasi, Penggunaan AI, Dll.)

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
> 
> Contoh lembar pernyataan diperoleh dari MKKI4450 Lampiran 2 Panduan TAPS: Skema Skripsi yang berisi pernyataan bebas plagiasi. Mungkin saja kurang ideal untuk langsung digunakan, disarankan isinya diubah hingga ikut memuat hal-hal yang perlu dinyatakan dengan transparan selain masalah plagiasi, misalnya:
>
> - Persetujuan publikasi yang mempersilakan hak kepada kampus atau institusi untuk mengunggah dan mempublikasikan karya tulis ilmiah ke perpustakaan digital.
>
> - Janji bahwa data, angka, atau hasil uji yang ditampilkan benar-benar nyata dan bukan hasil manipulasi---dilengkapi dengan pernyataan bahwa penulis siap menanggung segala akibat hukum jika di kemudian hari ditemukan kesalahan fatal atau pemalsuan data.
>
> - Pernyataan bahwa penelitian dibuat murni untuk kepentingan akademik atau ilmiah, serta penjelasan bahwa isi penelitian tidak mendapat pengaruh atau tekanan dari pihak sponsor yang dapat merusak objektivitas.
>
> - Pernyataan bahwa responden mau terlibat penelitian atas dasar kemauan sendiri tanpa paksaan dan dibolehkan untuk keluar kapan saja; ditambah pula dengan pernyataan peneliti bahwa data responden akan disamarkan demi menjaga privasi.
>
> - Pernyataan pemanfaatan akal imitasi (AI). Jika memakainya, diusahakan menyebutkan alat AI/LLM yang digunakan, versi/model, dan kontribusinya dengan jujur (misalnya menggunakan AI untuk membantu proses parafrase, menyusun _outline_ yang perlu dibahas, serta bercurah pikiran untuk meminta saran revisi setelah dokumen hampir selesai guna menyempurnakannya sebelum diserahkan).

#### Kata Pengantar

Isilah kata pengantar di dalam _file_ `kata-pengantar.tex` (`section/kata-pengantar.tex`). Tersedia contoh kata pengantar di dalamnya yang bisa dijadikan dasar untuk menulis dengan kata-kata Anda sendiri.

```latex
\chapter*{Kata Pengantar}
\addcontentsline{toc}{chapter}{Kata Pengantar}

%=========================================================%
%               TULIS KATA PENGANTAR DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%                                                         %
% [TIP] Sebaiknya jangan dibiasakan menulis gelar atau    %
% jabatan dari nama orang yang dicantumkan di Kata        %
% Pengantar. Penulisan yang tanpa mengurangi rasa hormat  %
% adalah dengan menyebutkan perannya.                     %
%                                                         %
% Contohnya "Gustin Galunggung, selaku profesor yang      %
% mengampu mata kuliah ... dan memberi bimbingan ..."     %
%=========================================================%

Tulis isi kata pengantar di sini.

% --- Tempat, Tanggal, dan Penulis ---
\vfill
\hfill\begin{tabular}{@{}c@{}} 
    \daerahMahasiswa, \tanggalLengkap \vspace{.2cm} \\
    \vspace*{2.1cm} \\ % <-- Setinggi Meterai Rp10.000
    \namaMahasiswa
\end{tabular}
\vfill
```

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/1546f3ef-29bf-40ff-93ca-3398fff61168" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2664c121-d79f-4183-b679-d5fb326188b3" />
> <img width="16" />
> </picture>
> Caution
>
> Jangan hapus bagian kode ini karena digunakan untuk memunculkan tempat, tanggal, bidang penandatanganan, dan nama penulis.
>
> ```latex
> % --- Tempat, Tanggal, dan Penulis ---
> \vfill
> \hfill\begin{tabular}{@{}c@{}} 
>     \daerahMahasiswa, \tanggalLengkap \vspace{.2cm} \\
>     \vspace*{2.1cm} \\ % <-- Setinggi Meterai Rp10.000
>     \namaMahasiswa
> \end{tabular}
> \vfill
> ```

#### Pendahuluan (Bab 1)

Isilah bab pendahuluan di dalam _file_ `pendahuluan.tex` (`section/pendahuluan.tex`). Dalamnya sudah disiapkan subbab `\section` Latar Belakang, Rumusan Masalah, Tujuan Penelitian, dan Manfaat Penelitian. Anda bisa mengganti atau mengurangi subbab `\section` sesuai keperluan.

```latex
\chapter{Pendahuluan}

%=========================================================%
%              TULIS ISI PENDAHULUAN DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%          (Termasuk Panduan di Setiap Subbabnya)         %
% Contoh Teks Dapat Di-comment dengan Tanda "%" di Depan  %
%   jika Ingin Mempertahankan Panduan di Dalam File Ini   %
%=========================================================%

% --- Latar Belakang Masalah ---
\section{Latar Belakang}

Tulis latar belakang masalah di sini.



% --- Rumusan Masalah ---
\section{Rumusan Masalah}

Tulis rumusan masalahnya di sini.



% --- Tujuan Penelitian ---
\section{Tujuan Penelitian}

Tulis tujuan penelitian di sini.



% --- Manfaat Penelitian ---
\section{Manfaat Penelitian}

Tulis manfaat penelitian di sini.
```

#### Landasan Teori, Kajian Teori, atau Kajian Pustaka (Bab 2)

Tulislah landasan teori, kajian teori, atau kajian pustaka di _file_ `landasan-teori.tex` (`section/landasan-teori.tex`). Nama bab `\chapter` yang digunakan adalah Landasan Teori (`\chapter{Landasan Teori}`). Jika kebutuhannya berbeda, Anda bisa mengganti nama bab `Landasan Teori` dengan Kajian Teori, Kajian Pustaka, atau lainnya.

Bab Landasan Teori sudah tersedia subbab Kajian Teori, Penelitian Terdahulu, dan Kerangka Berpikir. Anda bisa mengubah, menambah, atau mengurangi subbab `\section` sesuai keperluan.

```latex
\chapter{Landasan Teori}

%=========================================================%
%              TULIS LANDASAN TEORI DI SINI               %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%          (Termasuk Panduan di Setiap Subbabnya)         %
% Contoh Teks Dapat Di-comment dengan Tanda "%" di Depan  %
%   jika Ingin Mempertahankan Panduan di Dalam File Ini   %
%=========================================================%

% --- Tinjauan Pustaka atau Kajian Teori ---
\section{Kajian Teori}

Paparkan teori-teori, konsep, atau hukum dasar yang melandasi topik penelitian di sini.



% --- Penelitian Terdahulu atau Kajian Komparasi Jurnal ---
\section{Penelitian Terdahulu yang Relevan}

Sajikan ulasan terhadap penelitian-penelitian sejenis di sini.



% --- Kerangka Berpikir ---
\section{Kerangka Berpikir}

Uraikan rangka pemikirannya di sini.



% --- Hipotesis ---
%
%     Dapat digunakan jika diperlukan dalam penelitian
%     kuantitatif
%
\section{Hipotesis Penelitian (Jika Diperlukan)}

Tuliskan kesimpulan atau jawaban sementara di sini.
```

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
>
> Jika penelitiannya bukan menggunakan metode kuantitatif (memakai perhitungan angka), Anda bisa membuang subjudul `\section{Hipotesis}` beserta teks di dalamnya.

#### Metode (Bab 3)

Isilah metode penelitian di dalam _file_ `metode.tex` (`section/metode.tex`). Bab Metode Penelitian memiliki subjudul `\section` Pendekatan Penelitian, Jenis Penelitian, Metode Penelitian, Lokasi dan Waktu Penelitian, Teknik Pengumpulan Data, serta Teknik Analisis Data. Aturlah subjudulnya sesuai kebutuhan.

```latex
\chapter{Metodologi Penelitian}

%=========================================================%
%             TULIS METODE PENELITIAN DI SINI             %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%          (Termasuk Panduan di Setiap Subbabnya)         %
% Contoh Teks Dapat Di-comment dengan Tanda "%" di Depan  %
%   jika Ingin Mempertahankan Panduan di Dalam File Ini   %
%=========================================================%

% --- Pendekatan Penelitian ---
%
%     Dapat digabung dengan subbab berikutnya menjadi
%     "Pendekatan dan Jenis Penelitian" agar lebih
%     efisien jika mau. Jangan lupa menghapus atau
%     memberi comment pada \section{Jenis Penelitian}
%     bila memutuskan untuk menggabung keduanya.
%
\section{Pendekatan Penelitian}

Uraikan pendekatan penelitian yang digunakan di sini.



% --- Jenis Penelitian ---
%
%     Dapat dihapus bila ingin digabung ke subbab sebelumnya.
%
\section{Jenis Penelitian}

Jabarkan jenis penelitiannya di sini.



% --- Metode Penelitian ---
\section{Metode Penelitian}

Tulis metode penelitian yang dipakai di sini.



% --- Lokasi dan Waktu Penelitian ---
\section{Lokasi dan Waktu Penelitian}

Deskripsikan lokasi dan waktu penelitian di sini.



% --- Teknik Pengumpulan Data ---
%
%     Judul dapat diganti menjadi "Populasi, Sampel, dan Teknik
%     Pengumpulan" jika mau.
%
%     Bila berkaitan dengan teknik komputer, Teknik Pengumpulan
%     Data dapat disesuaikan menjadi "Teknik Pengumpulan
%     Kebutuhan"
%
\section{Teknik Pengumpulan Data}

Tulis teknik pengumpulan data yang dipakai di sini.



% --- Teknik Analisis Data ---
\section{Teknik Analisis Data}

Tulis teknik analisis data yang digunakan di sini.
```

#### Hasil dan Pembahasan (Bab 4)

Isilah hasil dan pembahasan di dalam _file_ `hasil-dan-pembahasan.tex` (`section/hasil-dan-pembahasan.tex`). Bab Hasil dan Pembahasan ini menggunakan 3 subbab untuk memisahkan gambaran umum, penyajian data, dan pembahasan---yang berbeda dari contoh di dalam MKKI4450 Lampiran 2: TAPS Skema Skripsi. Jika penggunaan 3 subbab ini kurang disukai oleh pembimbing, Anda bisa membuang subbab `\section{Penyajian Hasil Penelitian}` beserta isinya.

```latex
% --- Hasil dan Pembahasan ---
\chapter{Hasil Penelitian dan Pembahasan}

%=========================================================%
%          TULIS ISI HASIL DAN PEMBAHASAN DI SINI         %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%          (Termasuk Panduan di Setiap Subbabnya)         %
% Contoh Teks Dapat Di-comment dengan Tanda "%" di Depan  %
%   jika Ingin Mempertahankan Panduan di Dalam File Ini   %
%=========================================================%

%------------------------ IMBAUAN ------------------------%
% Di bawah ini menggunakan tiga subbab, yang disarankan   %
% untuk memisah gambaran umum, penyajian data, dan        %
% bahasan. Jika pembimbing Anda kurang menyukai ini, Anda %
% dapat membuang subbab "Penyajian Hasil Penelitian" di   %
% bawah ini.                                              %
%---------------------------------------------------------%

% --- Gambaran Umum ---
\section{Gambaran Umum Subjek dan Objek Penelitian}

Jelaskan karakteristik objek penelitian di sini.



% --- Penyajian Hasil ---
\section{Penyajian Hasil Penelitian}

Sajikan data-data temuan ilmiah yang telah dikumpulkan di sini.



% --- Pembahasan ---
\section{Pembahasan}

Isi pembahasannya di sini.
```

#### Penutup (Bab 5)

Tulis isi bab penutup di dalam _file_ `penutup.tex` (`section/penutup.tex`). Nama bab yang digunakan adalah Kesimpulan dan Saran, seperti yang dicontohkan dalam MKKI4450 Lampiran 2: TAPS Skema Skripsi. Jika kurang suka, Anda bisa mengganti namanya menjadi Penutup (`\chapter{Penutup}`).

```latex
\chapter{Kesimpulan dan Saran}

%=========================================================%
%                  TULIS PENUTUP DI SINI                  %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%          (Termasuk Panduan di Setiap Subbabnya)         %
% Contoh Teks Dapat Di-comment dengan Tanda "%" di Depan  %
%   jika Ingin Mempertahankan Panduan di Dalam File Ini   %
%=========================================================%

%------------------------ IMBAUAN ------------------------%
% Dilarang keras memunculkan sitasi baru (seperti Menurut %
% Gustin (2026)...). Bab ini adalah paparan milik penulis %
% sehingga tidak boleh ada pemikiran orang lain yang      %
% diselipkan di sini.                                     %
%---------------------------------------------------------%

% --- Kesimpulan ---
\section{Kesimpulan}

Sajikan kesimpulan penelitian di sini.



% --- Saran ---
\section{Saran}

Uraikan saran di sini.
```

#### Ucapan Terima Kasih

Jika ingin menggunakan bab Ucapan Terima Kasih, silakan baca panduan [pengaktifan bagian Ucapan Terima Kasih](#ucapan-terima-kasih) dan ikuti langkah-langkahnya.

#### Lampiran

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
> 
> _Template_ ini langsung memunculkan bab lampiran. Jika penelitiannya tidak mengandung data dari hasil terjun ke lapangan, pameran surat perizinan, atau memang tidak membutuhkan lampiran, Anda bisa menyembunyikan Lampiran dengan memberi _comment_ `\include{section/lampiran.tex}` di _file_ `main.tex`.
>
> ```latex
> % Lampiran
> %\include{section/lampiran.tex}
> ```

Tulis dan tambahkan lampiran ke dalam _file_ `lampiran.tex` (`section/lampiran.tex`). Bab Lampiran 1, Lampiran 2, dan seterusnya bisa Anda buat sendiri dengan menggunakan `\chapter`.

```latex
\appendix

%===========================================================%
%             TULIS & TAMBAHKAN LAMPIRAN DI SINI            %
%                                                           %
%   Gunakan \chapter disertai nama lampiran untuk membuat   %
%      judul utama Lampiran A B C atau Lampiran 1 2 3.      %
%                                                           %
% \section dan \subsection dapat digunakan untuk lampiran   %
% lain yang lebih terperinci di bawah judul Lampiran utama. %
%                                                           %
% [Contoh] \chapter{Dokumentasi dan Bukti Pendukung}        %
%                                                           %
%          \section{Foto-foto Kegiatan Penelitian}          %
%          ...                                              %
%          \section{Transkrip Wawancara}                    %
%          ...                                              %
%===========================================================%

\chapter{Nama Lampiran}
```

</details>

<details>
<summary>Artikel Ilmiah</summary>

### _Artikel Ilmiah_

#### Abstrak

Abstrak dapat diisi di dalam _file_ `abstrak.tex` (`section/abstrak.tex`).

```latex
%==========================%
%     BAHASA INDONESIA     %
%==========================%

% --- Isi Teks Abstrak Bahasa Indonesia ---
%
%     Tulis isi teks abstrak Anda dengan maksimal 250 kata
%
\newcommand{\abstrak}{%
    Tulis isi abstrak di dalam sini.
}

% --- Kata Kunci ---
%
%     Maksimal 6 kata, diurutkan dari A sampai Z
%
\newcommand{\kataKunci}{Tulis kata kunci di dalam sini.}
```

#### Abstrak Bahasa Inggris (Jika Diwajibkan)

Jika diwajibkan memakai abstrak Bahasa Inggris, hilangkan _comment_ pada `\newcommand{\abstrakENG}` dan `\newcommand{\kataKunciENG}`, kemudian lanjutkan menulis isi abstrak sampai batas aman.

```latex
%========================%
%     BAHASA INGGRIS     %
%========================%

% --- Isi Teks Abstrak Bahasa Inggris ---
%
%     Tulis isi teks abstrak Anda dengan maksimal 250 kata
%
\newcommand{\abstrakENG}{%
    Tulislah abstrak Bahasa Inggris di dalam sini.
}

% --- Kata Kunci ---
%
%     Maksimal 6 kata, diurutkan dari A sampai Z
%
\newcommand{\kataKunciENG}{analysis, appropriateness, article, e-commerce, qualitative}

%------------------------ BATAS AMAN ------------------------
```

#### Pendahuluan (Bagian 1)

Isilah bagian pendahuluan di dalam _file_ `pendahuluan.tex` (`section/pendahuluan.tex`).

```latex
\section{Pendahuluan}
%======================================================%
%               TULIS PENDAHULUAN DI SINI              %
%                                                      %
%          Mulailah menulis dari \subsection           %
%      \subsection > \subsubsection > \paragraph       %
%      > \subparagraph                                 %
%                                                      %
%   Jangan Lupa untuk Menghapus Contoh di Bawah Ini    %
%======================================================%

Tulis isi pendahuluan dari sini.
```

#### Metode atau Kerangka Pikir (Bagian 2)

Metode atau kerangka pikir dapat diisi di dalam _file_ `metode-kerangka-pikir.tex` (`section/metode-kerangka-pikir.tex`). Nama bagian kedua dapat Anda pilih sendiri antara Metode atau Kerangka Pikir. Jika ingin menggunakan Kerangka Pikir, gantilah `Metode` pada bagian `\section{Metode}` dengan Kerangka Pikir.

```latex
%
% Tulisan "Metode" dapat diganti menjadi "Kerangka Pikir"
%
\section{Metode}
%======================================================%
%       TULIS METODE ATAU KERANGKA PIKIR DI SINI       %
%                                                      %
%          Mulailah menulis dari \subsection           %
%      \subsection > \subsubsection > \paragraph       %
%      > \subparagraph                                 %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis metode atau kerangka pikir dari sini.
```

#### Hasil dan Pembahasan (Bagian 3)

Isilah bagian hasil dan pembahasan di _file_ `hasil-dan-pembahasan.tex` (`section/hasil-dan-pembahasan.tex`). _File_ ini memiliki contoh subbagian untuk gambaran pada jenis karya tulisnya. Jika karya tulis berkaitan dengan Metode Penelitian, isinya biasanya ditemani dengan subbagian `\subsection` Hasil dan subbagian `\subsection` Pembahasan. 

Jika karya tulisnya konseptual yang mengandalkan Kerangka Pikir, nama bagian `\section` dapat diganti menjadi Pembahasan, lalu subbagiannya adalah jawaban atas rumusan masalah dari bagian Pendahuluan.

```latex
\section{Hasil dan Pembahasan}
%======================================================%
%          TULIS HASIL DAN PEMBAHASAN DI SINI          %
%                                                      %
%          Mulailah menulis dari \subsection           %
%      \subsection > \subsubsection > \paragraph       %
%      > \subparagraph                                 %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis hasil dan pembahasannya dari sini.
```

#### Simpulan/Kesimpulan (Bagian 4)

Tulislah isi bagian kesimpulan di dalam _file_ `simpulan.tex` (`section/simpulan.tex`). Nama bagian 4 yang dipakai ini adalah Kesimpulan dan Saran. Anda bisa menggantinya menjadi Simpulan, Kesimpulan, atau lainnya dengan mengganti tulisan `Kesimpulan dan Saran` pada kode `\section{Kesimpulan dan Saran}`.

```latex
%
% "Simpulan dan Saran" dapat diganti menjadi "Simpulan dan Rekomendasi",
% "Simpulan", atau "Kesimpulan"
%
\section{Simpulan dan Saran}
%======================================================%
%        TULIS SIMPULAN DAN/ATAU SARAN DI SINI         %
%                                                      %
%          Mulailah menulis dari \subsection           %
%      \subsection > \subsubsection > \paragraph       %
%      > \subparagraph                                 %
%                                                      %
% Jangan Lupa untuk Menghapus Contoh Soal di Bawah Ini %
%======================================================%

Tulis isi kesimpulan dan saran dari sini.
```

#### Ucapan Terima Kasih

Jika ingin menggunakan bab Ucapan Terima Kasih, bacalah panduan [pengaktifan bagian Ucapan Terima Kasih](#ucapan-terima-kasih) dan ikuti langkah-langkahnya.

</details>



<p align="center">
<img width="250" alt="Kucing Pasir Proyek" src="https://github.com/user-attachments/assets/336a366c-9603-40de-8e9b-50e223eca2c7" />
</p>

---

Sampai sini, Anda bisa lanjutkan membaca ke halaman Wiki berikutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Karakter,-Format-Teks,-dan-Paragraf">
<img alt="Static Badge" src="https://img.shields.io/badge/Karakter%2C%20Format%20Teks%2C%20dan%20Paragraf-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>