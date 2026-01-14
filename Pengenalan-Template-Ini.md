Setelah membaca halaman Pengenalan LaTeX mengenai istilah-istilah dasarnya, kini Anda siap untuk menyusun dokumen LaTeX dengan _template_ ini.

# Panduan _Template_

## Struktur Proyek dan _File_-nya

Isian _folder template_ yang telah Anda siapkan sebelumnya akan terlihat seperti ini.

```
/<FOLDER UTAMA ANDA>
├── 🗁 image
├── 🗁 pdf
├── 🗁 preset
├── 🗁 section
├── main.tex
├── reference.bib
└── variable.tex
```

- `main.tex`

   _File_ ini merupakan _file master_/utama yang berisi setelan _template_, pemanggilan _file_ `.tex` lain, yang menyatukan semua bagian dokumennya.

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
  
  Bagian yang tersedia pada _template_ **Lembar Jawaban Diskusi** dan **Buku Tugas Tutorial** adalah seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo Universitas Terbuka, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `soal.tex`adalah bagian Soal. Anda dapat menuliskan soal dengan menyalin tulisan dari naskah soal maupun melampirkan naskah soalnya (seperti gambar) dengan `\includegraphics` di _file_ ini.

  - `jawaban.tex` adalah bagian Jawaban. Anda dapat menuliskan jawabannya di _file_- ini.

  Bagian yang tersedia pada _template_  **Makalah** di antaranya seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo Universitas Terbuka, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `kata-pengantar.tex` adalah bagian Kata Pengantar. Tulislah isian kata pengantar di _file_ ini.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `kajian-teori.tex` adalah bagian Kajian Teori atau Kajian Pustaka. Tulislah isi kajian teori/pustaka di _file_ ini. Anda juga bisa mengganti namanya menjadi Kajian Pustaka dengan mengubah `\chapter{Kajian Teori}` menjadi `\chapter{Kajian Pustaka}`.

  - `pembahasan.tex` adalah bagian Pembahasan. Tulislah isi pembahasan di _file_ ini.

  - `penutup.tex` adalah bagian Penutup. Tulislah isi penutup di _file_ ini.

  Bagian yang tersedia pada _template_  **Artikel** _Biasa_ di antaranya seperti ini:

  - `cover.tex` adalah halaman sampul/_cover_ yang berisi keterangan mata kuliah, sesi, logo Universitas Terbuka, sedikit data diri dan data tutor pengampu. Untuk mengganti isi keterangan tersebut, Anda tidak perlu mengubah atau menulis di _file_ ini, melainkan hanya perlu diubah dari _file_ `variable.tex`.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `kajian-teori.tex` adalah bagian Kajian Teori atau Kajian Pustaka. Tulislah isi kajian teori/pustaka di _file_ ini. Anda juga bisa mengganti namanya menjadi Kajian Pustaka dengan mengubah `\section{Kajian Teori}` menjadi `\section{Kajian Pustaka}`.

  - `pembahasan.tex` adalah bagian Pembahasan. Tulislah isi pembahasan di _file_ ini.

  - `penutup.tex` adalah bagian Penutup. Tulislah isi penutup di _file_ ini.

  Bagian yang tersedia pada _template_  **Artikel Ilmiah** di antaranya seperti ini:

  - `abstrak.tex` adalah bagian Abstrak (berupa satu paragraf setelah judul & afiliasi dan sebelum Pendahuluan). Tulislah abstrak/ringkasannya di sini.

  - `pendahuluan.tex` adalah bagian Pendahuluan. Tulislah isi pendahuluan di _file_ ini.

  - `metode.tex` adalah bagian Metode Penelitian---tapi ada kalanya juga bagian kedua ini berupa Kerangka Pikir.  Tulislah isi kajian teori/pustaka di _file_ ini. Anda juga bisa mengganti Metode menjadi Kerangka Pikir dengan mengubah `\section{Metode}` menjadi `\chapter{Kerangka Pikir}`.

  - `pembahasan.tex` adalah bagian Pembahasan. Tulislah isi pembahasan di _file_ ini.

  - `penutup.tex` adalah bagian Penutup. Tulislah isi penutup di _file_ ini.


## Spesifikasi dan Setelan Dokumen

### Artikel Ilmiah

- Ukuran Kertas: A4
- Ukuran Margin: 2,5cm semua sisi (kiri, bawah, kanan, atas)
- _Font & Typeface_:
  - _Serif_/Utama: Times New Roman
  - _Sans Serif_: Latin Modern Sans
  - _Monospace_: Latin Modern Mono Light
  - Matematika: XITS Math (menyerupai Times atau Times New Roman)
- _Line Spacing_:
  - 1,0 untuk judul artikel, afiliasi penulis, abstrak, kata kunci, keterangan gambar/tabel/kode, sumber gambar/tabel/kode, catatan/_footnote_ tabel
  - 1,5 untuk keseluruhan isi artikel (dari pendahuluan sampai akhir)
- Ukuran _Font_:
  - 14pt untuk judul artikel
  - 12pt untuk bagian/_heading_ (_section_, _subsection_, _subsubsection_, _paragraph_, _subparagraph_) yang berlaku untuk "Abstrak" hingga "Daftar Pustaka", dan seluruh isi dokumen
  - 11pt untuk keterangan gambar/tabel/kode, sumber gambar/tabel/kode, dan _footnote_ tabel
  - 10pt untuk kata kunci dalam abstrak, dan nomor halaman
- _Citation Style_: APA 6th (dibantu dengan BibTeX dan `apacite`)

### Artikel, Makalah, Lembar Jawaban Diskusi Tutorial, Buku Tugas Tutorial

- Ukuran Kertas: A4
- Ukuran Margin: 3cm semua sisi (kiri, bawah, kanan, atas)
- _Font & Typeface_:
  - _Serif_/Utama: Times New Roman
  - _Sans Serif_: Latin Modern Sans
  - _Monospace_: Latin Modern Mono Light
  - Matematika: XITS Math (menyerupai Times atau Times New Roman)
- _Line Spacing_:
  - 1,0 untuk judul tulisan, keterangan gambar/tabel/kode, sumber gambar/tabel/kode, catatan/_footnote_ tabel
  - 1,5 untuk keseluruhan isi tulisan
- Ukuran _Font_:
  - ≈20pt untuk judul Lembar Jawaban Diskusi Tutorial
  - ≈17pt untuk judul Makalah, Artikel Biasa, dan Buku Tugas Tutorial
  - ≈14pt untuk subjudul Makalah, Artikel Biasa, dan Buku Tugas Tutorial
  - 12pt sebagai ukuran tulisan utama di seluruh isi dokumen.
  - 11pt untuk keterangan gambar/tabel/kode, sumber gambar/tabel/kode, dan _footnote_ tabel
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


# Penyetelan _Template_ Sederhana

_Template_ ini memiliki beberapa fitur yang dapat Anda setel sesuai keperluan.

## _Typeface/Font_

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

- **Latin Modern Mono** adalah _typeface/font_ yang digunakan sebagai _default_ di _template_ ini. Untuk memilih Latin Modern Mono, buat kodenya menjadi seperti ini.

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

- **Cascadia Code** adalah _typeface/font_ _monospace_ yang tersedia di Windows 10 atau sebarunya. Untuk memilih Cascadia Code, buat kodenya menjadi seperti ini.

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
  \setmonofont{Latin Modern Mono Light}[Scale=MatchLowercase] % LM (ada di TeXLive)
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

## Penomoran _Heading_

## Bahasa Sitasi APA

## _Compile Mark_

# Cara Penggunaan

## Mengisi Informasi Penting sebagai Variabel

## Mulai Menulis di _File_ `.tex` dalam _Folder_ `section`

### Abstrak

### Kata Pengantar

> [!CAUTION]
> Jangan hapus bagian akhir ini (nama kota, tanggal, dan nama)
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


### Pendahuluan, Kajian Teori, Pembahasan, Penutup

