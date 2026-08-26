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
glossary.tex ## Penyimpan daftar istilah (glosarium)
main.tex :::highlight ## File utama sebagai pemersatu
reference.bib ## Penyimpan referensi/daftar pustaka
variable.tex ## Penyimpan data penting
```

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

  - `pembahasan.tex` adalah bagian Pembahasan. Tulislah isi pembahasan di _file_ ini.

  - `penutup.tex` adalah bagian Penutup. Tulislah isi penutup di _file_ ini.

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

  - `lembar-pernyataan-anti-plagiasi` adalah bagian Lembar Pernyataan untuk menunjukkan bahwa karya tulis ini ditulis oleh Anda (baik sebagai penulis atau rangkap kerja juga sebagai peneliti) serta tidak plagiat. Tidak plagiat bukan berarti 0% karena sesungguhnya penulis dituntut menggunakan sumber referensi, dan itu artinya tidak 100% original. Originalitas hanyalah banyak pencolongan yang sulit dideteksi. Anda boleh mengubah atau menulis kembali lembar pernyataan bebas plagiasi sesuai kebutuhan di _file_ ini.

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

  - `kesimpulan-dan-saran.tex` adalah bagian yang mirip dengan Penutup. Tulislah isinya di _file_ ini. Anda juga bisa mengganti namanya menjadi Penutup dengan mengubah `Kesimpulan dan Saran` pada bagian `\chapter{Kesimpulan dan Saran}` jika diperlukan.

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

### _Lembar Jawaban, Buku Tugas, Makalah, dan Makalah_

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

| _Package_ | Keterangan | Sumber |
|---|---|---|
| `geometry` | Mengatur tata letak halaman (_margin_, _paper size_, dsb.). | [CTAN](https://www.ctan.org/pkg/geometry) / [GitHub](https://github.com/ho-ho-ho/geometry) |
| `hyperref` | Membuat _hyperlink_ dalam dokumen (_TOC_, referensi, _URL_). | [CTAN](https://www.ctan.org/pkg/hyperref) / [GitHub](https://github.com/latex3/hyperref) |
| `apacite` | Paket untuk gaya sitasi dan daftar pustaka APA. | [CTAN](https://www.ctan.org/pkg/apacite) |
| `babel` | Memungkinkan penyesuaian bahasa dalam dokumen LaTeX. | [CTAN](https://www.ctan.org/pkg/babel) |
| `graphicx` | Menyertakan gambar dalam berbagai format (`jpg`, `png`, `pdf`). | [CTAN](https://www.ctan.org/pkg/graphicx) |
| `xcolor` | Menyediakan fungsi untuk menggunakan warna dalam dokumen. | [CTAN](https://www.ctan.org/pkg/xcolor) / [GitHub](https://github.com/latex3/xcolor) |
| `amsmath` | Kumpulan alat untuk penulisan persamaan matematika yang canggih. | [CTAN](https://www.ctan.org/pkg/amsmath) |
| `amsthm` | Menyediakan lingkungan untuk teorema, definisi, dan sejenisnya. | [CTAN](https://www.ctan.org/pkg/amsthm) |
| `amssymb` | Koleksi simbol matematika tambahan. | [CTAN](https://www.ctan.org/pkg/amssymb) |
| `xfrac` | Membuat pecahan diagonal (`xfrac`) yang lebih elegan. | [CTAN](https://www.ctan.org/pkg/xfrac) |
| `unicode-math` | Menggunakan _font Unicode_ untuk matematika. | [CTAN](https://www.ctan.org/pkg/unicode-math) / [GitHub](https://github.com/wspr/unicode-math) |
| `float` | Mengontrol penempatan objek _float_ (gambar, tabel) dengan lebih presisi. | [CTAN](https://www.ctan.org/pkg/float) |
| `tabularray` | Cara modern dan fleksibel untuk membuat tabel yang kompleks. | [CTAN](https://www.ctan.org/pkg/tabularray) |
| `fontenc` | Mengatur _encoding font_, biasanya `T1` untuk _font_ Latin. | [CTAN](https://www.ctan.org/pkg/fontenc) |
| `fontspec` | Menggunakan _font_ sistem yang terinstal (seperti _TrueType_ atau _OpenType_). | [CTAN](https://www.ctan.org/pkg/fontspec) |
| `listings` | Menyertakan kode sumber dengan _syntax highlighting_. | [CTAN](https://www.ctan.org/pkg/listings) / [GitHub](https://github.com/latex3/listings) |
| `lstfiracode` | Paket untuk penyesuaian `listings` agar menggunakan font Fira Code. | [CTAN](https://www.ctan.org/pkg/lstfiracode) |
| `parskip` | Menambah spasi antar-paragraf, namun menghilangkan _indent_ bawaan LaTeX. | [CTAN](https://www.ctan.org/pkg/parskip) |
| `setspace` | Mengatur spasi baris teks (single, double, 1.5). | [CTAN](https://www.ctan.org/pkg/setspace) |
| `caption` | Menyesuaikan tampilan _caption_ untuk gambar dan tabel. | [CTAN](https://www.ctan.org/pkg/caption) |
| `titlesec` | Mengatur _format_ judul bagian (_section, subsection_) dengan lebih detail. | [CTAN](https://www.ctan.org/pkg/titlesec) |
| `tocloft` | Memodifikasi daftar isi, daftar gambar, dan daftar tabel. | [CTAN](https://www.ctan.org/pkg/tocloft) |
| `enumitem` | Mengontrol tata letak _item_ dalam daftar (`itemize`, `enumerate`). | [CTAN](https://www.ctan.org/pkg/enumitem) |
| `fancyhdr` | Membuat _header_ dan _footer_ yang _customizable_. | [CTAN](https://www.ctan.org/pkg/fancyhdr) / [GitHub](https://github.com/latex3/fancyhdr) |
| `lastpage` | Digunakan untuk mengetahui nomor halaman terakhir dari dokumen. | [CTAN](https://www.ctan.org/pkg/lastpage) |
| `tcolorbox` | Membuat _box_ dan _frame_ dengan teks di dalamnya. | [CTAN](https://ctan.org/pkg/tcolorbox) |

> [!NOTE]
> Di versi _template_ saat ini, ada beberapa _package_ yang di-_comment_ karena kurang diperlukan, namun Anda tetap bisa memuat _package_ tersebut saat benar-benar diperlukan.
> 
> - `lstfiracode` tidak dimuat sejak adanya perubahan _typeface/font monospace_ bawaan menjadi Latin Modern Mono.



<h1 align="center">Penyetelan <i>Template</i> Sederhana</h1>
<img src="https://github.com/user-attachments/assets/e7cc08a5-a2f3-49ec-9605-80e0aa970bba" />

_Template_ ini memiliki beberapa fitur yang dapat Anda setel sesuai keperluan.

## _Typeface/Font_ ![fontspec](https://img.shields.io/badge/fontspec-package?style=flat-square&logo=hackthebox&logoColor=white&color=midnightblue)

> Setelan bawaan yang digunakan adalah:
> 
> - _Serif_: **Times New Roman**
> - _Sans-Serif_: **Latin Modern Sans**
> - _Monospace_: **Latin Modern Mono**
> - _Math_: **XITS Math**

Setelan ini tersedia di `main.tex` pada bagian kode berikut:

```tex
%========================%
% FONT & FONT SELECTIONS %
%========================%

\usepackage[T1]{fontenc}
\usepackage{fontspec}

% Serif/Main Font --------------------------- %
%\setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
\setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
%\setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
%\setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

% Sans-Serif ----------------------------------------- %
\setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
%\setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
%\setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
%\setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri

% Monospace ----------------------------------------------- % 
\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
%\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
%\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
%    BoldFont={Cascadia Code Bold},
%    ItalicFont={Cascadia Code Light Italic},
%    BoldItalicFont={Cascadia Code Bold Italic},
%    Scale=MatchLowercase
%]
%\setmonofont{Fira Code Light}[                  % Fira Code
%    BoldFont={Fira Code Medium},
%    Contextuals=Alternate,
%    Scale=MatchLowercase
%]
%\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
%    Contextuals={Alternate},
%    BoldFont={JetBrains Mono Bold},
%    BoldItalicFont={JetBrains Mono Bold Italic},
%    ItalicFont={JetBrains Mono Thin Italic},
%    Scale=MatchLowercase
%]

% Font Matematika -------------- %
%\setmathfont{Latin Modern Math} % Samaan dgn Latin Modern
\setmathfont{XITS Math}          % Samaan dgn Times/TNR
```

Kode di atas terdiri dari setelan _font_ utama/serif, _font sans-serif_, _font monospace_, dan _font_ matematika.

### _Serif_ (sebagai _Font_ Utama)

- **Times New Roman**. TNR adalah _typeface/font_ yang digunakan secara _default_ pada _template_ ini. Untuk memilih Times New Roman, buat kodenya menjadi seperti ini.

  ```tex
  % Serif/Main Font --------------------------- %
  %\setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
  \setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
  %\setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
  %\setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

  ```
> [!CAUTION]
> Beberapa layanan LaTeX _online_ tidak memiliki _typeface/font_ Times New Roman yang seharusnya, yang menyebabkan _ligature_-nya tidak bekerja. Saat ini, layanan LaTeX _online_ yang memiliki TNR ber-_ligature_ adalah **TeX Page**.
> 
> <p align="center">
> <img width="60%" src="https://github.com/user-attachments/assets/d11a798f-bf9d-41b3-8d89-1f74b8597b48" />
> </p>
> 
> Jika hasil kompilasinya menunjukkan huruf `fi` yang bertabrakan (seperti gambar di atas), sebaiknya Anda ganti dengan _typeface/font_ alternatif yang serupa.

- **Computer Modern Roman**. CMR adalah _typeface/font_ _default_-nya LaTeX (yang masih murni). Untuk memilih Computer Modern Roman, berikan tanda `%` pada semua _typeface/font_ yang tersedia sehingga kodenya menjadi seperti ini.

  ```tex
  % Serif/Main Font --------------------------- %
  %\setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
  %\setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
  %\setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
  %\setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

  ```

- **Latin Modern Roman**. ![Static Badge](https://img.shields.io/badge/Computer%20Modern%20Roman-m?style=flat-square&label=Alternatif&color=black) 
Untuk memilih Latin Modern Roman, buatlah kodenya menjadi seperti ini.

  ```tex
  % Serif/Main Font --------------------------- %
  \setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
  %\setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
  %\setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
  %\setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

  ```

- **TeX Gyre Termes**. ![Static Badge](https://img.shields.io/badge/Times%20New%20Roman-m?style=flat-square&label=Alternatif&color=black) 
Untuk memilih TeX Gyre Termes, buatlah kodenya menjadi seperti ini.

  ```tex
  % Serif/Main Font --------------------------- %
  %\setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
  %\setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
  \setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
  %\setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

  ```

- **XITS**. ![Static Badge](https://img.shields.io/badge/Times%20New%20Roman-m?style=flat-square&label=Alternatif&color=black) 
Untuk memilih XITS, buatlah kodenya menjadi seperti ini.

  ```tex
  % Serif/Main Font --------------------------- %
  %\setmainfont{Latin Modern Roman}             % LM (ada di TeXLive)
  %\setmainfont{Times New Roman}[Ligatures=Rare] % TNR + Ligature
  %\setmainfont{TeX Gyre Termes}                % Alternatif Mirip TNR (ada di TeXLive)
  \setmainfont{XITS}                           % Alternatif Mirip TNR (ada di TeXLive)

  ```

### _Sans-Serif_

- **Computer Modern Sans** adalah _typeface/font_ yang digunakan pada LaTeX murni. Untuk memilih Computer Modern Sans, berikan tanda `%` pada semua pilihannya sehingga kodenya menjadi seperti ini.

  ```tex
  % Sans-Serif ----------------------------------------- %
  %\setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
  %\setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
  %\setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
  %\setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri
  ```

- **Latin Modern Sans** ![Static Badge](https://img.shields.io/badge/Computer%20Modern%20Sans-m?style=flat-square&label=Alternatif&color=black) 
LMS adalah _typeface/font_ yang digunakan secara _default_ pada _template_ ini. Untuk memilih Latin Modern Sans, buat kodenya menjadi seperti ini.

  ```tex
  % Sans-Serif ----------------------------------------- %
  \setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
  %\setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
  %\setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
  %\setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri
  ```

- **Alegreya Sans**. Untuk memilih Alegreya Sans, buat kodenya menjadi seperti ini.

  ```tex
  % Sans-Serif ----------------------------------------- %
  %\setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
  \setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
  %\setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
  %\setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri
  ```

- **Noto Sans**. Untuk memilih Noto Sans, buat kodenya menjadi seperti ini.

  ```tex
  % Sans-Serif ----------------------------------------- %
  %\setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
  %\setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
  \setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
  %\setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri
  ```

- **Calibri**. Untuk memilih Calibri, buat kodenya menjadi seperti ini.

  ```tex
  % Sans-Serif ----------------------------------------- %
  %\setsansfont{Latin Modern Sans}[Scale=MatchLowercase]  % LM (ada di TeXLive)
  %\setsansfont{Alegreya Sans}[Scale=MatchLowercase]     % Alegreya (ada di TeXLive)
  %\setsansfont{Noto Sans}[Scale=MatchLowercase]         % Noto
  \setsansfont{Calibri}[Scale=MatchUppercase]           % Calibri
  ```

### _Monospace_

- **Computer Modern Mono** adalah _typeface/font_ bawaan LaTeX murni. Untuk memilih Computer Modern Mono, berikan tanda `%` pada semua pilihannya sehingga kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  %\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  %\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  %\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
  %    BoldFont={Cascadia Code Bold},
  %    ItalicFont={Cascadia Code Light Italic},
  %    BoldItalicFont={Cascadia Code Bold Italic},
  %    Scale=MatchLowercase
  %]
  %\setmonofont{Fira Code Light}[                  % Fira Code
  %    BoldFont={Fira Code Medium},
  %    Contextuals=Alternate,
  %    Scale=MatchLowercase
  %]
  %\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
  %    Contextuals={Alternate},
  %    BoldFont={JetBrains Mono Bold},
  %    BoldItalicFont={JetBrains Mono Bold Italic},
  %    ItalicFont={JetBrains Mono Thin Italic},
  %    Scale=MatchLowercase
  %]
  ```

- **Latin Modern Mono** ![Static Badge](https://img.shields.io/badge/Computer%20Modern%20Mono-m?style=flat-square&label=Alternatif&color=black) 
LMM adalah _typeface/font_ yang digunakan sebagai _default_ di _template_ ini. Untuk memilih Latin Modern Mono, buat kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  \setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  %\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  %\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
  %    BoldFont={Cascadia Code Bold},
  %    ItalicFont={Cascadia Code Light Italic},
  %    BoldItalicFont={Cascadia Code Bold Italic},
  %    Scale=MatchLowercase
  %]
  %\setmonofont{Fira Code Light}[                  % Fira Code
  %    BoldFont={Fira Code Medium},
  %    Contextuals=Alternate,
  %    Scale=MatchLowercase
  %]
  %\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
  %    Contextuals={Alternate},
  %    BoldFont={JetBrains Mono Bold},
  %    BoldItalicFont={JetBrains Mono Bold Italic},
  %    ItalicFont={JetBrains Mono Thin Italic},
  %    Scale=MatchLowercase
  %]
  ```

- **Courier New** umumnya tersedia di Windows. Untuk memilih Cascadia Code, buat kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  %\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  \setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  %\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
  %    BoldFont={Cascadia Code Bold},
  %    ItalicFont={Cascadia Code Light Italic},
  %    BoldItalicFont={Cascadia Code Bold Italic},
  %    Scale=MatchLowercase
  %]
  %\setmonofont{Fira Code Light}[                  % Fira Code
  %    BoldFont={Fira Code Medium},
  %    Contextuals=Alternate,
  %    Scale=MatchLowercase
  %]
  %\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
  %    Contextuals={Alternate},
  %    BoldFont={JetBrains Mono Bold},
  %    BoldItalicFont={JetBrains Mono Bold Italic},
  %    ItalicFont={JetBrains Mono Thin Italic},
  %    Scale=MatchLowercase
  %]
  ```

- **Cascadia Code** umumnya tersedia di Windows 10 dan sebarunya. Untuk memilih Cascadia Code, buat kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  %\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  %\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  \setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
      BoldFont={Cascadia Code Bold},
      ItalicFont={Cascadia Code Light Italic},
      BoldItalicFont={Cascadia Code Bold Italic},
      Scale=MatchLowercase
  ]
  %\setmonofont{Fira Code Light}[                  % Fira Code
  %    BoldFont={Fira Code Medium},
  %    Contextuals=Alternate,
  %    Scale=MatchLowercase
  %]
  %\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
  %    Contextuals={Alternate},
  %    BoldFont={JetBrains Mono Bold},
  %    BoldItalicFont={JetBrains Mono Bold Italic},
  %    ItalicFont={JetBrains Mono Thin Italic},
  %    Scale=MatchLowercase
  %]
  ```

- **Fira Code**. Untuk memilih Fira Code, buat kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  %\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  %\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  %\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
  %    BoldFont={Cascadia Code Bold},
  %    ItalicFont={Cascadia Code Light Italic},
  %    BoldItalicFont={Cascadia Code Bold Italic},
  %    Scale=MatchLowercase
  %]
  \setmonofont{Fira Code Light}[                  % Fira Code
      BoldFont={Fira Code Medium},
      Contextuals=Alternate,
      Scale=MatchLowercase
  ]
  %\setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
  %    Contextuals={Alternate},
  %    BoldFont={JetBrains Mono Bold},
  %    BoldItalicFont={JetBrains Mono Bold Italic},
  %    ItalicFont={JetBrains Mono Thin Italic},
  %    Scale=MatchLowercase
  %]
  ```

- **JetBrains Mono**. Untuk memilih JetBrains Mono, buat kodenya menjadi seperti ini.

  ```tex
  % Monospace ----------------------------------------------- % 
  %\setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
  %\setmonofont{Courier New}[Scale=MatchLowercase] % Courier New (Windows < 10)
  %\setmonofont{Cascadia Code Light}[              % Cascadia Code (Windows >= 10)
  %    BoldFont={Cascadia Code Bold},
  %    ItalicFont={Cascadia Code Light Italic},
  %    BoldItalicFont={Cascadia Code Bold Italic},
  %    Scale=MatchLowercase
  %]
  %\setmonofont{Fira Code Light}[                  % Fira Code
  %    BoldFont={Fira Code Medium},
  %    Contextuals=Alternate,
  %    Scale=MatchLowercase
  %]
  \setmonofont{JetBrains Mono Thin}[              % JetBrains Mono
      Contextuals={Alternate},
      BoldFont={JetBrains Mono Bold},
      BoldItalicFont={JetBrains Mono Bold Italic},
      ItalicFont={JetBrains Mono Thin Italic},
      Scale=MatchLowercase
  ]
  ```

### Matematika (_Math_)

- **Computer Modern Roman** adalah _typeface/font_ yang digunakan pada LaTeX murni. Untuk memilih Computer Modern Roman, berikan tanda `%` pada semua pilihannya sehingga kodenya menjadi seperti ini.

  ```tex
  % Font Matematika -------------- %
  %\setmathfont{Latin Modern Math} % Samaan dgn Latin Modern
  %\setmathfont{XITS Math}          % Samaan dgn Times/TNR
  ```

- **Latin Modern Roman** ![Static Badge](https://img.shields.io/badge/Computer%20Modern%20Roman-m?style=flat-square&label=Alternatif&color=black) 
LMR adalah _typeface/font_ yang digunakan secara _default_ pada _template_ ini. Untuk memilih Latin Modern Roman, buatlah kodenya menjadi seperti ini.

  ```tex
  % Font Matematika -------------- %
  \setmathfont{Latin Modern Math} % Samaan dgn Latin Modern
  %\setmathfont{XITS Math}          % Samaan dgn Times/TNR
  ```

- **XITS Math**. ![Static Badge](https://img.shields.io/badge/Times%20New%20Roman-m?style=flat-square&label=Kembaran&color=black) 
Untuk memilih XITS Math, buatlah kodenya menjadi seperti ini.

  ```tex
  % Font Matematika -------------- %
  %\setmathfont{Latin Modern Math} % Samaan dgn Latin Modern
  \setmathfont{XITS Math}          % Samaan dgn Times/TNR
  ```

## Penomoran _Heading_ ![titlesec](https://img.shields.io/badge/titlesec-package?style=flat-square&logo=hackthebox&logoColor=white&color=darkslateblue)

> Setelan bawaan yang digunakan adalah:
> 
> - _**Alphanumeric**_ untuk _template_ Lembar Jawaban Diskusi Tutorial, Buku Tugas Tutorial, Makalah, dan Artikel
> - _**Multilevel**_ untuk _template_ Artikel Ilmiah

Setelan ini tersedia di `main.tex` pada bagian kode seperti ini.

```tex
%============================%
% FORMATTING TEKS & PARAGRAF %
%============================%

\usepackage{titlesec}

% PILIH SATU ---------------------------------------------

% Alphanumeric Numbering (biasa/besar)
\input{preset/alphanumeric-numbering-heading.tex}
%\input{preset/alphanumeric-numbering-heading-bigfirst.tex}

% Multilevel Numbering (biasa/besar)
%\input{preset/multilevel-numbering-heading.tex}
%\input{preset/multilevel-numbering-heading-bigfirst.tex}
```

Ada juga yang sepert ini.

```tex
%============================%
% FORMATTING TEKS & PARAGRAF %
%============================%

\usepackage{titlesec}

% PILIH SATU ------------------------------------
% Numbering Alphanumeric
\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
%\input{preset/multilevel-numbering-heading.tex}
```

Atau juga seperti ini.

```tex
%============================%
% FORMATTING TEKS & PARAGRAF %
%============================%

\usepackage{titlesec}

% PILIH SATU ------------------------------------
% Numbering Alphanumeric
%\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
\input{preset/multilevel-numbering-heading.tex}
% Numbering Hanya untuk Level Rendah
%\input{preset/lowlevel-numbering-heading.tex}
```

Setiap _template_ memiliki kesediaan format penomoran yang berbeda-beda.

### _Alphanumeric Numbering_

Penomoran _alphanumeric_ umumnya banyak dipakai pada karya tulis di Indonesia. Urutan jenis di setiap _level heading_ umumnya adalah `I, II, III` > `A, B, C` > `1, 2, 3` > `a, b, c` > `1), 2), 3)` > `a), b), c)` > `(1), (2), (3)` > `(a), (b), (c)`

<img src="https://github.com/user-attachments/assets/d45f0a77-fb88-4075-bf6b-efea7be98e01" />

Anda dapat memilih penomoran _alphanumeric_ dengan membuang tanda `%` pada `\input{preset/alphanumeric-numbering-heading.tex}`, sehingga kodenya menjadi seperti ini.

```tex
% PILIH SATU ---------------------------------------------

% Alphanumeric Numbering (biasa/besar)
\input{preset/alphanumeric-numbering-heading.tex}
%\input{preset/alphanumeric-numbering-heading-bigfirst.tex}

% Multilevel Numbering (biasa/besar)
%\input{preset/multilevel-numbering-heading.tex}
%\input{preset/multilevel-numbering-heading-bigfirst.tex}
```

```tex
% PILIH SATU ------------------------------------
% Numbering Alphanumeric
\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
%\input{preset/multilevel-numbering-heading.tex}
```

```tex
% PILIH SATU ------------------------------------
% Numbering Alphanumeric
\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
%\input{preset/multilevel-numbering-heading.tex}
% Numbering Hanya untuk Level Rendah
%\input{preset/lowlevel-numbering-heading.tex}
```

### _Alphanuneric Numbering Big First_

> [!NOTE]
> Jenis penomoran ini hanya ada untuk _template_ Lembar Jawaban Diskusi Tutorial dan Buku Tugas Tutorial.

Penomoran _alphanumeric big first_ hanyalah _alphanumeric_ dengan ukuran _font heading level_ 1 yang dibuat besar.

<p align="center">
<img width="33%" src="https://github.com/user-attachments/assets/1e0ce90e-a8f0-46d5-8f81-5bea987a4125" />
</p>

Anda dapat memilih penomoran _alphanumeric big first_ dengan membuang tanda `%` pada `\input{preset/alphanumeric-numbering-heading-bigfirst.tex}`, sehingga kodenya menjadi seperti ini.

```tex
% PILIH SATU ---------------------------------------------

% Alphanumeric Numbering (biasa/besar)
%\input{preset/alphanumeric-numbering-heading.tex}
\input{preset/alphanumeric-numbering-heading-bigfirst.tex}

% Multilevel Numbering (biasa/besar)
%\input{preset/multilevel-numbering-heading.tex}
%\input{preset/multilevel-numbering-heading-bigfirst.tex}
```

### _Multilevel Numbering_

Penomoran _multilevel_ umumnya dipakai sebagai bawaan LaTeX. Urutan jenis di setiap _level heading_ disusun dengan angka tambahan, seperti `1, 2, 3` > `1.1, 1.2, 1.3` > `1.1.1, 1.1.2, 1.1.3` > `1.1.1.1, 1.1.1.2, 1.1.1.3` > dan seterusnya.

<img src="https://github.com/user-attachments/assets/ecab5b68-3657-45a5-be7b-39a6b0687e9e" />

Anda dapat memilih penomoran _multilevel_ dengan membuang tanda `%` pada `\input{preset/multilevel-numbering-heading.tex}`, sehingga kodenya menjadi seperti ini.

```tex
% PILIH SATU ---------------------------------------------

% Alphanumeric Numbering (biasa/besar)
%\input{preset/alphanumeric-numbering-heading.tex}
%\input{preset/alphanumeric-numbering-heading-bigfirst.tex}

% Multilevel Numbering (biasa/besar)
\input{preset/multilevel-numbering-heading.tex}
%\input{preset/multilevel-numbering-heading-bigfirst.tex}
```

```tex
% PILIH SATU ------------------------------------
% Numbering Alphanumeric
%\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
\input{preset/multilevel-numbering-heading.tex}
```

```tex
% PILIH SATU ------------------------------------
% Numbering Alphanumeric
%\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
\input{preset/multilevel-numbering-heading.tex}
% Numbering Hanya untuk Level Rendah
%\input{preset/lowlevel-numbering-heading.tex}
```

### _Multilevel Numbering Big First_

> [!NOTE]
> Jenis penomoran ini hanya ada untuk _template_ Lembar Jawaban Diskusi Tutorial dan Buku Tugas Tutorial.

Penomoran _multilevel big first_ hanyalah _multilevel_ dengan ukuran _font heading level_ 1 yang dibuat besar.

<p align="center">
<img width="33%" src="https://github.com/user-attachments/assets/89d172e5-c8e7-441e-b8e5-b8d09eeb27ab" />
</p>

Anda dapat memilih penomoran _multilevel big first_ dengan membuang tanda `%` pada `\input{preset/multilevel-numbering-heading-bigfirst.tex}`, sehingga kodenya menjadi seperti ini.

```tex
% PILIH SATU ---------------------------------------------

% Alphanumeric Numbering (biasa/besar)
%\input{preset/alphanumeric-numbering-heading.tex}
%\input{preset/alphanumeric-numbering-heading-bigfirst.tex}

% Multilevel Numbering (biasa/besar)
%\input{preset/multilevel-numbering-heading.tex}
\input{preset/multilevel-numbering-heading-bigfirst.tex}
```

### _Low Level Numbering_

> [!NOTE]
> Penomoran _low level_ hanya tersedia untuk _template_ Artikel Ilmiah.

Pada penomoran _low level_, semua _heading_ yang tidak berparagraf tidak memiliki nomor, sedangkan penomoran hanya dipakai untuk _heading_ berparagraf.

<p align="center">
<img width="33%" src="https://github.com/user-attachments/assets/43458238-55c9-40df-a39a-065264c97b85" />
</p>

Anda dapat memilih penomoran _low level_ dengan membuang tanda `%` pada `\input{preset/lowlevel-numbering-heading.tex}`, sehingga kodenya menjadi seperti ini.

```tex
% PILIH SATU ------------------------------------
% Numbering Alphanumeric
%\input{preset/alphanumeric-numbering-heading.tex}
% Numbering Multilevel Number
%\input{preset/multilevel-numbering-heading.tex}
% Numbering Hanya untuk Level Rendah
\input{preset/lowlevel-numbering-heading.tex}
```



## Bahasa Sitasi APA ![apacite](https://img.shields.io/badge/apacite-package?style=flat-square&logo=hackthebox&logoColor=white&color=olive)

> Setelan bahasa APA bawaan yang digunakan adalah **Bahasa Campuran**.

Setelan ini tersedia di `main.tex` pada bagian kode seperti ini.

```
% Bahasa APA 6
%\input{preset/APA-bahasa-indonesia.tex}
\input{preset/APA-bahasa-campuran.tex}
```

### Bahasa Inggris

Gaya sitasi APA yang asli sebenarnya berbahasa Inggris. Untuk memakai APA Bahasa Inggris, berikan tanda `%` pada semua pilihan yang ada sehingga kodenya menjadi seperti ini.

```
% Bahasa APA 6
%\input{preset/APA-bahasa-indonesia.tex}
%\input{preset/APA-bahasa-campuran.tex}
```

### Bahasa Indonesia

APA pada versi Bahasa Indonesia di _template_ ini akan menerjemahkan semua singkatan dan istilahnya.

Perintah | Istilah Asli (EN) | Terjemahan (ID) | Keterangan
-- | -- | -- | --
`\refname` / `\bibname` | References / Bibliography | Daftar Pustaka | Judul bagian atau bab referensi.
`\bibnodate` | n.d. (no date) | t.t. | Singkatan untuk "tanpa tanggal".
`\BIP` | in press | dalam proses terbit | Karya yang sudah diterima tapi belum naik cetak.
`\bibmessage` | Message | Pesan | Untuk entri berupa pesan elektronik/komunikasi.
`\bibcomputersoftware` | Computer software | Perangkat lunak | Kategori perangkat lunak komputer.
`\bibprogramminglanguage` | Programming language | Bahasa pemrograman | Identitas bahasa pemrograman yang dipakai.
|||
`\BOthers` | et al. | dkk. | Singkatan dari "dan kawan-kawan".
`\BIn` | In | Dalam | Digunakan untuk bab dalam buku kumpulan tulisan.
`\BED` / `\BEDS` | Ed. / Eds. | Penyunt. | Singkatan untuk Penyunting (Editor).
`\BTRANS` | Trans. | Penerj. | Singkatan untuk Penerjemah.
`\BCHAIR` | Chair | Ketua | Biasanya untuk ketua simposium atau konferensi.
|||
`\BVOL` / `\BVOLS` | Vol. / Vols. | Jilid | Menunjukkan volume buku.
`\BNUM` / `\BNUMS` | No. | No. | Menunjukkan nomor edisi jurnal.
`\BEd` | ed. | ed. | Singkatan untuk "edisi".
`\BCHAP` | chap. | bab | Menunjuk pada bab spesifik dalam buku.
`\BPG` | p. | h. | Singkatan "halaman" (tunggal).
`\BPGS` | pp. | hlm. | Singkatan "halaman" (jamak/rentang).
|||
`\BTR` | Tech. Rep. | Lap. Tek. | Singkatan dari Laporan Teknis.
`\BPhD` | Doctoral dissertation | Disertasi doktor | Karya tulis akhir jenjang S3.
`\BMTh` | Master's thesis | Tesis magister | Karya tulis akhir jenjang S2.
`\BUMTh` | Unpub. master's thesis | Tesis magister tidak diterbitkan | Status jika tesis tidak masuk repositori publik.
|||
`\BAvailFrom` | Available from | Tersedia dari | Menunjukkan lokasi keberadaan dokumen.
`\BRetrieved` | Retrieved ... from | Diakses ..., dari | Keterangan tanggal akses situs web.
`\BRetrievedFrom` | Retrieved from | Diakses dari | Keterangan sumber tanpa tanggal akses.


> [!NOTE]
> Penerjemahan istilah dan singkatan APA dalam Bahasa Indonesia bersifat tidak sempurna. Contohnya bilangan ordinal pada `1st ed.`, `2nd ed.`, `3rd ed.`, `4th ed.` akan tetap tampil seperti itu.

Untuk memakai APA Bahasa Indonesia, buatlah kodenya menjadi seperti ini.

```
% Bahasa APA 6
\input{preset/APA-bahasa-indonesia.tex}
%\input{preset/APA-bahasa-campuran.tex}
```

### Bahasa Campuran

APA Bahasa Campuran pada _template_ ini hanya menerjemahkan istilah APA-nya saja, sedangkan singkatan akan dipertahankan dengan bahasa aslinya.

Perintah | Istilah Asli (EN) | Terjemahan (ID) | Keterangan
-- | -- | -- | --
`\refname` / `\bibname` | References / Bibliography | Daftar Pustaka | Judul bagian atau bab referensi.
`\BIP` | in press | dalam proses terbit | Karya yang sudah diterima tapi belum naik cetak.
`\bibmessage` | Message | Pesan | Untuk entri berupa pesan elektronik/komunikasi.
`\bibcomputersoftware` | Computer software | Perangkat lunak | Kategori perangkat lunak komputer.
`\bibprogramminglanguage` | Programming language | Bahasa pemrograman | Identitas bahasa pemrograman yang dipakai.
|||
`\BIn` | In | Dalam | Digunakan untuk bab dalam buku kumpulan tulisan.
`\BCHAIR` | Chair | Ketua | Biasanya untuk ketua simposium atau konferensi.
|||
`\BPhD` | Doctoral dissertation | Disertasi doktor | Karya tulis akhir jenjang S3.
`\BMTh` | Master's thesis | Tesis magister | Karya tulis akhir jenjang S2.
`\BUMTh` | Unpub. master's thesis | Tesis magister tidak diterbitkan | Status jika tesis tidak masuk repositori publik.
|||
`\BAvailFrom` | Available from | Tersedia dari | Menunjukkan lokasi keberadaan dokumen.
`\BRetrieved` | Retrieved ... from | Diakses ..., dari | Keterangan tanggal akses situs web.
`\BRetrievedFrom` | Retrieved from | Diakses dari | Keterangan sumber tanpa tanggal akses.

Untuk memakai APA Bahasa Campuran, buatlah kodenya menjadi seperti ini.

```
% Bahasa APA 6
%\input{preset/APA-bahasa-indonesia.tex}
\input{preset/APA-bahasa-campuran.tex}
```


## _Compile Mark_

> _Compile mark_ **tidak digunakan** dalam setelan bawaan _template_-nya.

_Compile mark_ hanyalah sebuah tanda berupa tulisan `Di-compile dengan LaTeX pada <TANGGAL>` di bagian paling bawah pada halaman Daftar Pustaka/Referensi. Setelan ini ada di `main.tex` pada bagian dalam _environment_ `document`.

```tex
\begin{document}

    ...

    % Compile Mark
    %\vfill
    %{\footnotesize\noindent Di-\textit{compile} dengan \LaTeX\ pada \tanggalLengkap}
```

Untuk memunculkan _compile mark_-nya, buanglah tanda `%` di bagian tersebut sehingga kodenya menjadi seperti ini.

```tex
% Compile Mark
\vfill
{\footnotesize\noindent Di-\textit{compile} dengan \LaTeX\ pada \tanggalLengkap}
```


# Cara Penggunaan

## Mengisi Informasi Penting sebagai Variabel di `variable.tex`

Untuk _template_ **Lembar Jawaban Diskusi**, **Buku Tugas Tutorial**, **Makalah**, dan **Artikel**, bagian `variable.tex` yang perlu Anda isi adalah di _Normal Text Variable_ seperti ini.

```tex
%======================%
% NORMAL TEXT VARIABLE %
%======================%

\newcommand{\judul}{Tugas \skemaTutorial\ \tugasKe}

% Informasi Mata Kuliah, Sesi, Tugas, dan Tutor
\newcommand{\skemaTutorial}{Tutorial \textit{Online}}
\newcommand{\sesiKe}{3}
\newcommand{\tugasKe}{1}
\newcommand{\tanggalLengkap}{\today}
\newcommand{\tahun}{\the\year}

\newcommand{\namaMataKuliah}{Pengendalian Berbasis Desktop}
\newcommand{\kodeMataKuliah}{STSI9999}
\newcommand{\KodeMataKuliah}{STSI-9999}

\newcommand{\kodeKelas}{256}

\newcommand{\namaTutorPengampu}{Revo Wibowo, S.Pd., M.Pd., M.Sc.}

% Informasi Mahasiswa
\newcommand{\namaMahasiswa}{Yoeru Sandaru}
\newcommand{\nimMahasiswa}{081298765432}
\newcommand{\programStudi}{Sains Data}
\newcommand{\kodeProgramStudi}{/257}
\newcommand{\fakultas}{Sains dan Teknologi}
\newcommand{\kodeFakultas}{/127}
\newcommand{\utDaerah}{UT Medan}
\newcommand{\kodeUTDaerah}{/28}
\newcommand{\perguruanTinggi}{Universitas Terbuka}
```

Sedangkan pada _template_ **Artikel Ilmiah**, bagian `variable.tex` yang perlu diisi adalah di _Normal Text Variable_ seperti ini.

```tex
%======================%
% NORMAL TEXT VARIABLE %
%======================%

\newcommand{\judul}{Judul Artikel Ilmiah dengan Maksimal Dua Belas Kata}

% Informasi Waktu
\newcommand{\tanggalLengkap}{\today}
\newcommand{\tahun}{\the\year}

% Informasi Mahasiswa
\newcommand{\namaMahasiswa}{Yoeru Sandaru}
\newcommand{\niMahasiswa}{081298765432}
\newcommand{\programStudi}{Matematika}
\newcommand{\fakultas}{Fakultas Sains dan Teknologi}
\newcommand{\utDaerah}{UT Medan}
\newcommand{\perguruanTinggi}{Universitas Terbuka}
\newcommand{\daerahMahasiswa}{Medan}
\newcommand{\negaraMahasiswa}{Indonesia}

\newcommand{\emailMahasiswa}{\niMahasiswa @ecampus.ut.ac.id} % Email E-Campus sesuai NIM

% Informasi Tutor/Dosen Pembimbing
\newcommand{\namaDosen}{Revo Wibowo}
\newcommand{\niDosen}{081298765432}
\newcommand{\programStudiDosen}{Matematika}
\newcommand{\fakultasDosen}{Fakultas Sains dan Teknologi}
\newcommand{\utDaerahDosen}{UT Medan}
\newcommand{\perguruanTinggiDosen}{Universitas Terbuka}
\newcommand{\daerahDosen}{Medan}
\newcommand{\negaraDosen}{Indonesia}

\newcommand{\emailDosen}{bowo@ecampus.ut.ac.id}
```

> [!NOTE]
> Anda tidak perlu mengubah isi variabel `\judul` pada _template_ **Lembar Jawaban Diskusi** dan **Buku Tugas Tutorial**.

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
> \newcommand{\emailMahasiswa}{\niMahasiswa @ecampus.ut.ac.id} % Email E-Campus sesuai NIM
> ```
> 
> Isian bawaan di atas akan memakai akun _e-campus_ berdasarkan Nomor Induk Mahasiswa. Jika Anda memiliki _e-mail_ pribadi ataupun spesial, Anda dapat menggantinya menjadi seperti contoh ini.
>
> ```tex
> \newcommand{\emailMahasiswa}{sandaruyoe13@gmail.com}
> ```
>
> ```tex
> \newcommand{\emailMahasiswa}{yoe@ecampus.ut.ac.id}
> ```

## Mulai Menulis di _File_ `.tex` dalam _Folder_ `section`

### Abstrak (Artikel Ilmiah)

Bagian Abstrak berada di `section/abstrak.tex` dengan isi seperti ini.

```tex
\begin{abstract}
    \itshape\noindent\normalsize
    % Tulis Abstrak Bahasa Indonesia di Sini
    Abstrak merupakan rangkuman dari isi tulisan dalam format yang sangat singkat, terdiri dari satu paragraf dengan jumlah kata 150--200 kata. Abstrak memberikan informasi yang jelas tentang isi artikel dengan menunjukkan hasil utama yang diperoleh beserta kesimpulannya. Abstrak bukan ringkasan dari isi artikel sehingga tidak memuat tabel, gambar, dan daftar pustaka.
    
    \vspace{\baselineskip}\normalfont\noindent\footnotesize
    % Tulis Kata Kuncinya di Sini
    \textbf{Kata Kunci}: Tiga sampai lima kata kunci yang ditulis dengan huruf kecil dan berurut sesuai abjad
\end{abstract}

%=================================%
%      ABSTRAK BAHASA INGGRIS     %
% Dapat digunakan jika diperlukan %
%=================================%

%\begin{otherlanguage}{english}
%\begin{abstract}
%    \itshape\noindent\normalsize
%    % Tulis Abstrak Bahasa Inggris di Sini
%    An abstract is a summary of the content of a paper in a very concise format, consisting of one paragraph with 150-200 words. The abstract provides clear information about the content of the article by presenting the main results obtained and their conclusions. The abstract is not a summary of the content of the article, so it does not include tables, figures, or references.
%    
%    \vspace{\baselineskip}\normalfont\itshape\noindent\footnotesize
%    % Tulis Kata Kuncinya di Sini
%    \textbf{Keywords}: Three to five keywords written in lowercase letters and listed in alphabetical order
%\end{abstract}
%\end{otherlanguage}
```

#### Satu Abstrak: Bahasa Indonesia

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/6a977461-2311-4cd5-87a5-4985e7c186ff" />
</p>

Untuk menulis satu abstrak saja, cukup tulis saja mengikuti format ini.

```tex
\begin{abstract}
    \itshape\noindent\normalsize
    % Tulis Abstrak Bahasa Indonesia di Sini
    Tulis abstraknya di sini.
    
    \vspace{\baselineskip}\normalfont\noindent\footnotesize
    % Tulis Kata Kuncinya di Sini
    \textbf{Kata Kunci}: Tulis kata kunci di sini.
\end{abstract}
```

#### Dua Abstrak: Bahasa Indonesia dan Bahasa Inggris

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ebeb4079-ceb2-4ed2-a265-0db4159d5301" />
</p>

Untuk memakai dua abstrak (Bahasa Indonesia dan Bahasa Inggris), buanglah tanda `%` pada bagian yang memuat abstrak Bahasa Inggris sehingga kodenya menjadi seperti ini.

```tex
%=================================%
%      ABSTRAK BAHASA INGGRIS     %
% Dapat digunakan jika diperlukan %
%=================================%

\begin{otherlanguage}{english}
\begin{abstract}
    \itshape\noindent\normalsize
    % Tulis Abstrak Bahasa Inggris di Sini
    An abstract is a summary of the content of a paper in a very concise format, consisting of one paragraph with 150-200 words. The abstract provides clear information about the content of the article by presenting the main results obtained and their conclusions. The abstract is not a summary of the content of the article, so it does not include tables, figures, or references.
    
    \vspace{\baselineskip}\normalfont\itshape\noindent\footnotesize
    % Tulis Kata Kuncinya di Sini
    \textbf{Keywords}: Three to five keywords written in lowercase letters and listed in alphabetical order
\end{abstract}
\end{otherlanguage}
```

Tulislah isi abstrak berbahasa Inggris dengan mengikuti format seperti ini.

```tex
%=================================%
%      ABSTRAK BAHASA INGGRIS     %
% Dapat digunakan jika diperlukan %
%=================================%

\begin{otherlanguage}{english}
\begin{abstract}
    \itshape\noindent\normalsize
    % Tulis Abstrak Bahasa Inggris di Sini
    Tulis abstrak berbahasa Inggris di sini.
    
    \vspace{\baselineskip}\normalfont\itshape\noindent\footnotesize
    % Tulis Kata Kuncinya di Sini
    \textbf{Keywords}: Tulis kata kunci berbahasa Inggris di sini.
\end{abstract}
\end{otherlanguage}
```


### Kata Pengantar (Makalah)

Bagian Kata Pengantar berada di `section/kata-pengantar.tex` dengan isian seperti ini.

```tex
\chapter*{Kata Pengantar}

%=========================================================%
%               TULIS KATA PENGANTAR DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

Puji syukur kehadirat Tuhan Yang Maha Esa atas rahmat dan karunia-Nya, sehingga penulis dapat menyelesaikan makalah dengan judul ``\judul'' ini dengan baik dan tepat waktu. Makalah ini disusun untuk memenuhi tugas ke-\tugasKe\ mata kuliah \namaMataKuliah.

Penyusunan makalah ini tidak lepas dari bimbingan dan bantuan dari berbagai pihak. Oleh karena itu, pada kesempatan ini penulis ingin mengucapkan terima kasih yang sebesar-besarnya kepada:

\begin{enumerate}[]
    \item \namaTutorPengampu, selaku tutor mata kuliah \namaMataKuliah yang telah memberikan materidan arahan selama proses penyusunan makalah ini.
    \item Orang tua dan keluarga yang selalu memberikan dukungan moral dan material.
    \item Teman-teman komunitas Prodi \programStudi\  yang telah bekerja sama,  memberi saran, dan berbagi ilmu.
    \item Semua pihak yang tidak dapat penulis sebutkan satu per satu, atas kontribusi dan dukungannya.
\end{enumerate}

Penulis menyadari bahwa makalah ini masih jauh dari sempurna. Oleh karena itu, kritik dan saran yang membangun dari pembaca sangat penulis harapkan demi perbaikan di masa mendatang. Semoga makalah ini dapat memberikan manfaat serta wawasan bagi pembaca.

\vfill
\hfill \daearhMahasiswa, \tanggalLengkap

\linesskip{1}

\hfill \namaMahasiswa
\vfill
```

Tulislah isi kata pengantar dengan mengikuti format seperti ini.

```tex
\chapter*{Kata Pengantar}

%=========================================================%
%               TULIS KATA PENGANTAR DI SINI              %
% Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini %
%=========================================================%

Tulis di sini.

\vfill
\hfill \daearhMahasiswa, \tanggalLengkap

\linesskip{1}

\hfill \namaMahasiswa
\vfill
```

> [!CAUTION]
> Jangan hapus bagian akhir ini karena digunakan untuk menampilkan nama kota, tanggal, dan nama Anda.
> 
> ```tex
> \vfill
> \hfill \daearhMahasiswa, \tanggalLengkap
> 
> \linesskip{1}
> 
> \hfill \namaMahasiswa
> \vfill
> ```


### Pendahuluan, Kajian Teori, Pembahasan, Penutup, dan Bagian Lainnya

Untuk bagian-bagian ini, Anda hanya perlu menulis isi tulisan Anda di bawah bagian petunjuk seperti ini.

```tex
%============================================================%
%               TULIS ISI <NAMA BAGIAN> DI SINI              %
%   Jangan Lupa untuk Menghapus Contoh Tulisan di Bawah Ini  %
%============================================================%

Tulis di sini.

```

> [!TIP]
> Untuk _template_ **Makalah**, ada kalanya makalah bagian kedua memakai **Kajian Pustaka**, **Kerangka Pikir**, atau **Metode** alih-alih **Kajian Teori**. Nama bagian tersebut berada di baris 1 seperti ini.
> 
> ```tex
> \chapter{Kajian Teori}
> ```
> 
> Anda dapat mengganti `Kajian Teori` dengan nama lain sesuai keperluan.

> [!TIP]
> Untuk _template_ **Artikel**, ada kalanya makalah bagian kedua memakai **Kajian Pustaka**, **Kerangka Pikir**, atau **Metode** alih-alih **Kajian Teori**. Nama bagian tersebut berada di baris 1 seperti ini.
> 
> ```tex
> \section{Kajian Teori}
> ```
> 
> Anda dapat mengganti `Kajian Teori` dengan nama lain sesuai keperluan.

> [!TIP]
> Untuk _template_ **Artikel Ilmiah**, ada kalanya bagian kedua memakai nama **Kerangka Pikir**, **Kajian Pustaka**, **Kajian Teori**, atau lainnya alih-alih **Metode**. Nama bagian tersebut berada di baris 1 seperti ini.
> 
> ```tex
> \section{Metode}
> ```
> 
> Anda dapat mengganti `Metode` dengan nama lain sesuai keperluan.

---

Sampai sini, Anda bisa lanjutkan membaca ke halaman Wiki berikutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Karakter,-Format-Teks,-dan-Paragraf">
<img alt="Static Badge" src="https://img.shields.io/badge/Karakter%2C%20Format%20Teks%2C%20dan%20Paragraf-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>