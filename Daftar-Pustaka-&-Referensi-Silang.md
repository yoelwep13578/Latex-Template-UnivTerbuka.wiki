<h1 align="center">Mengenal Sistem Manajemen Referensi</h1>

LaTeX memakai sistem manajemen referensi untuk memisahkan data sumber sitasi (disimpan dalam _file_ `.bib`) dengan tampilan sitasi yang muncul di dalam dokumen. Data tersebut cukup dimasukkan di dalam _file_ `.bib` (`reference.bib`), lalu Anda dapat mengutipnya berkali-kali dengan format tampilan yang konsisten dan otomatis menyesuaikan diri (nomor urut, urutan abjad, dsb.) setiap kali dokumen di-_compile_ ulang.

Ada dua mesin utama yang dapat memproses _file_ `.bib` tersebut, yaitu **BibTeX** dan **BibLaTeX**.

## BibTeX (Mesin Klasik)

BibTeX adalah program pemroses referensi yang sudah ada sejak lama dan menjadi standar bawaan LaTeX. Cara kerja yang terjadi saat memakai LaTeX murni kira-kira seperti ini:

1. Anda menuliskan data pustaka di dalam `reference.bib` menggunakan _entry_ seperti `@article`, `@book`, dll.
2. Di dokumen `.tex`, Anda memanggil paket gaya sitasi (`\bibliographystyle{...}`) dan lokasi _file_ pustaka (`\bibliography{...}`).
3. Anda akan menjalankan program `bibtex` untuk memproses `.bib` menjadi daftar pustaka dan sitasi yang dapat ditampilkan mengutip.
4. Anda menjalankan proses kompilasi dokumen dari `pdflatex`/`lualatex`--> `bibtex` --> `pdflatex`/`lualatex` (2x) agar sitasi, referensi silang, dan daftar pustaka bisa tampil dengan benar.

*File* gaya tampilan yang dipakai BibTeX adalah `.bst` (_bibliography style_) untuk menentukan urutan _field_ serta format keluaran sitasi & referensi. Pada _template_ ini, _file citation style_ yang digunakan di antaranya `apacite`, `IEEEtran`, `IEEEtranN` (khusus `natbib`).

## BibLaTeX (Mesin Modern)

BibLaTeX adalah program yang lebih baru dan lebih fleksibel yang ditujukan untuk menggantikan BibTeX, umumnya dipasangkan dengan _backend_ Biber. Cara kerja yang terjadi di LaTeX murni adalah seperti ini:

1. Anda menuliskan data pustaka di `reference.bib`. Sebagian besar _entry_ dan _field_ mirip BibTeX, tetapi ada beberapa yang menjadi tambahan (misalnya _entry_  `@online` atau _field_ `date` pengganti `year`/`month`/`day`).
2. Di dokumen `.tex`, Anda memuat paket `\usepackage[style=..., backend=biber]{biblatex}` dan menuliskan `\addbibresource{reference.bib}`.
3. Anda akan menjalankan `biber` (`bibtex` tidak akan dipakai) untuk memproses data pustaka.
4. Anda menjalankan proses kompilasi dokumen dari `pdflatex`/`lualatex`--> `biber` --> `pdflatex`/`lualatex` (2x) seperti biasanya.

BibLaTeX memerlukan `biber` sebagai program tambahan (harus tersedia di distribusi TeX Anda, umumnya sudah ada di TeX Live/MiKTeX modern). Anda perlu mempertimbangkan untuk kembali memakai BibTeX jika karya tulis Anda mau diterbitkan dengan menyerahkan transkrip LaTeX-nya.

> [!IMPORTANT]
> BibTeX klasik (dan gaya-gayanya seperti `apacite`, `IEEEtran`, `IEEEtranN`) berjalan lancar di pdfLaTeX maupun LuaLaTeX. BibLaTeX dengan Biber juga kompatibel dengan kedua mesin tersebut, namun beberapa gaya BibLaTeX (misalnya yang memakai simbol Unicode lanjutan) bekerja lebih optimal di LuaLaTeX.

## Perbedaan BibTeX dan BibLaTeX

| Aspek | BibTeX | BibLaTeX |
|---|---|---|
| Program pemroses | `bibtex` | `biber` |
| Paket di _preamble_ | Tidak wajib (bawaan LaTeX) | `biblatex` |
| Perintah daftar pustaka | `\bibliography{...}` | `\addbibresource{...}` dan `\printbibliography` |
| _Field_ tanggal | `year`, `month`, `day` terpisah | Bisa disatukan sebagai `date={YYYY-MM-DD}` |

## Cara Kompilasi Bib

### _Cara Memakai BibTeX (termasuk_ `apacite`, `IEEEtran`, `IEEEtranN`_)_

Gambaran umum saat memakai LaTeX murni biasanya melakukan hal berikut:

1. Tulis data pustaka di `reference.bib`.
2. Panggil `\bibliographystyle{NAMA_GAYA}` dan `\bibliography{reference}` di dokumen `.tex` (untuk `IEEEtranN`, tambahkan juga `\usepackage{natbib}` di _preamble_).
3. Jalankan `pdflatex`/`xelatex`/`lualatex` sekali (untuk menghasilkan info sitasi awal).
4. Jalankan `bibtex NAMA_FILE` (tanpa ekstensi `.tex`) untuk memproses `reference.bib`.
5. Jalankan `pdflatex`/`xelatex`/`lualatex` dua kali lagi agar nomor sitasi dan daftar pustaka tampil benar.

> Di _editor_ LaTeX modern, langkah 3-5 biasanya berjalan otomatis saat Anda menekan tombol "Compile"/"Recompile" beberapa kali, atau otomatis terdeteksi dari pengaturan proyek dokumennya.

Pada _template_ ini, langkah 2 dapat disederhanakan dengan memasang setelan `bibstyle` untuk memilih gaya selingkung sitasi & referensi. Lanjutannya Anda hanya perlu menulis data pustaka dan memulai proses kompilasi dokumennya.

### _Cara Memakai BibLaTeX (termasuk_ `biblatex-apa`, `biblatex-ieee`_)_

> [!IMPORTANT]
> Penyediaan BibLaTeX pada _template_ ini memerlukan mesin pemroses Biber, jadi pastikan dulu bahwa Biber sudah terpasang.
> 
> <details>
> <summary>Cara instal Biber di MikTeX (Windows)</summary>
> 
> Biber sudah disediakan saat memasang MikTeX. Jika kurang yakin memiliki Biber, instal saja dengan cara berikut:
> 
> 1. Cari dan buka **MikTeX Console** (ada di _Start Menu_)
> 2. Pada _sidebar_ kiri, pilih **_Packages_**
> 3. Cari `biber` atau `biber-windows-x64` di pencarian
> 4. Pilih _package_ tersebut lalu klik **_Install_** atau **_Update_**
> </details>
>
> <details>
> <summary>Cara instal Biber di TeXLive</summary>
> 
> Buka terminal dan jalankan perintah instalasi Biber melalui `tlmgr`
> 
> ```bash
> tlmgr install biber
> ```
> </details>
>
> <details>
> <summary>Cara instal Biber di distribusi Linux</summary>
> 
> Jika TeXLive diinstal melalui _package manager_ seperti `apt`, `pacman`, `dnf`, dan lainnya, disarankan memasang Biber dari _package manager_ Linux. Pemasangan cara ini tidak perlu dilakukan jika Biber yang terpasang dalam `tlmgr` bisa digunakan oleh _editor LaTeX_ Anda.
> 
> **Debian dan Turunannya**
> ```bash
> sudo apt install biber
> ```
>
> **Arch**
> ```bash
> sudo pacman -S biber
> ```
>
> **Fedora**
> ```bash
> sudo dnf install biber
> ```
>
> **openSUSE**
> ```bash
> sudo zypper install biber
> ```
>
> </details>

Beberapa hal berikut perlu dilakukan saat memakai LaTeX murni:

1. Tulis data pustaka di `reference.bib`.
2. Panggil `\usepackage[style=apa, backend=biber]{biblatex}` (atau `style=ieee`) di preamble, lalu `\addbibresource{reference.bib}`.
3. Tempatkan `\printbibliography` di lokasi daftar pustaka akan tampil.
4. Jalankan `pdflatex`/`xelatex`/`lualatex` sekali.
5. Jalankan `biber NAMA_FILE` (tanpa ekstensi `.tex`) untuk memproses `reference.bib`.
6. Jalankan `pdflatex`/`xelatex`/`lualatex` dua kali lagi.

> Di _editor_ LaTeX modern, langkah 3-5 biasanya berjalan otomatis saat Anda menekan tombol "_Compile_"/"_Recompile_" beberapa kali, atau otomatis terdeteksi dari pengaturan proyek dokumennya.

Pada _template_ ini, langkah 2 dapat disederhanakan dengan memasang setelan `biblatex` dan `bibstyle` untuk memilih gaya selingkung sitasi & referensi yang sesuai untuk BibLaTeX. Selanjutnya Anda hanya perlu menulis data pustaka dan memulai proses kompilasi dokumennya.



<br><br><br><br><br>
<h1 align="center">Gaya Selingkung, Bahasa, dan Cara Menulis Bib</h1>

## Gaya Selingkung Sitasi dan Referensi

### _APA 6_

Pada _template_ ini, APA 6 (`bibstyle=apa6`) dipilih sebagai setelan bawaan.

<details>
<summary>Perintah yang dijalankan di LaTeX murni</summary>

```latex
\usepackage[natbibapa]{apacite}
\bibliographystyle{apacite}

\begin{document}
    ...
    \bibliography{reference.bib}
    ...
\end{document}
```
</details>

Bagi yang mau menggunakan APA 6 dengan BibLaTeX di _template_ ini, tambahkan setelan `biblatex` di dalam _document class_ `artikelmakalah`.

<details>
<summary>Perintah yang dijalankan di LaTeX murni</summary>

```latex
\usepackage[backend=biber, style=apa6, natbib=true]{biblatex}
\addbibresource{reference.bib}

\begin{document}
    ...
    \printbibliography
    ...
\end{document}
```
</details>

### _APA 7_

APA 7 hanya bisa digunakan dengan BibLaTeX. Untuk memakainya di _template_ ini, tambahkan setelan `biblatex` dan `bibstyle=apa` di dalam _document class_ `artikelmakalah`.

<details>
<summary>Perintah yang dijalankan di LaTeX murni</summary>

```latex
\usepackage[backend=biber, style=apa, natbib=true]{biblatex}
\addbibresource{reference.bib}

\begin{document}
    ...
    \printbibliography
    ...
\end{document}
```
</details>

### _IEEE_

Untuk memakai IEEE di _template_ ini, tambahkan setelan `bibstyle=ieee` di dalam _document class_ `artikelmakalah`.

<details>
<summary>Perintah yang dijalankan di LaTeX murni</summary>

```latex
\usepackage[numbers, sort&compress]{natbib}
\bibliographystyle{IEEEtranN}

\begin{document}
    ...
    \bibliography{reference.bib}
    ...
\end{document}
```

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Note
>
> Opsi `numbers` membuat `natbib` beralih dari sitasi _author-year_ (bawaan) ke sitasi nomor, sehingga `\citep{key}` menghasilkan `[1]` dan `\citet{key}` menghasilkan `Sucipto [1]`. Opsi `sort&compress` hanya untuk menggabung beberapa sitasi yang dipanggil dalam satu perintah (`[1]–[3]` alih-alih `[1], [2], [3]`). 
>
> Perintah `\citeyear{key}` terkecuali dari opsi `numbers` sehingga tetap menampilkan tahun.
</details>

Sementara untuk memakainya dengan BibLaTeX, tambahkan lagi `biblatex` sehingga Anda punya `biblatex` dan `bibstyle=ieee` di _document class_ `artikelmakalah`. 

<details>
<summary>Perintah yang dijalankan di LaTeX murni</summary>

```latex
\usepackage[backend=biber, style=ieee, sorting=none, natbib=true]{biblatex}
\DeclareLanguageMapping{indonesian}{indonesian-ieee}
\addbibresource{reference.bib}

\begin{document}
    ...
    \printbibliography
    ...
\end{document}
```
</details>


## Bahasa Gaya Selingkung Sitasi & Referensi

Setelah memilih gaya selingkung sitasi & referensi, ada situasi yang mengharuskan semua istilahnya menggunakan padanan Bahasa Indonesia. Pada BibTeX yang menggunakan `apacite` (APA 6) dan `IEEEtranN` (IEEE) di _template_ ini, bahasanya dapat Anda pilih menggunakan setelan `biblang` di _document class_ `artikelmakalah`. Pilihan yang tersedia di antaranya:

- Bahasa Inggris (tidak pakai `biblang`) untuk memakai bahasa aslinya, mengingat APA dan IEEE adalah organisasi yang dinamai dalam bahasa Inggris pula.

- Bahasa Campuran (`biblang=campuran`) untuk memakai Bahasa Indonesia, namun istilah Bahasa Inggris yang umum akan dipertahankan. Contohnya _et al., Editor (ed. / eds.), Online, Slide, Podcast,_ dan lainnya.

- Bahasa Indonesia (`biblang=indonesia`) untuk memakai padanan Bahasa Indonesia. Istilah _et al._ akan diganti menjadi dkk., _Editor_ menjadi Penyunting (penyunt.), _Online_ menjadi Daring, _Slide_ menjadi Salindia, _Podcast_ menjadi Siniar, dan lainnya.

Namun, bahasa pada BibLaTeX sepenuhnya dikendalikan dari setelan bahasa di `babel` (dalam _file_ `main.tex`). _Template_ ini menggunakan `indonesian` sebagai bawaannya.

> [!NOTE]
> Setelan `biblang` pada _document class_ untuk BibLaTeX akan diabaikan.


## Format Dasar

```bibtex
@ENTRY{KATA_TUNJUK,
    FIELD={ISIAN_FIELD},
    ...
}
```
Atau
```bibtex
@ENTRY{KATA_TUNJUK,
    FIELD="ISIAN_FIELD",
    ...
}
```

- `ENTRY` adalah jenis pustaka yang akan ditambahkan. Dapat diisi seperti `@article`, `@book`, `@online`, `@misc`, dll.
- `KATA_TUNJUK` adalah _citekey_/kata tunjuk yang akan digunakan untuk memanggil rujukan dari pustaka ini. Dapat diisi dengan bebas, namun biasanya berformat seperti `namabelakang2026:julukantulisan` atau bisa juga `namabelakang-2026:julukantulisan`.
- `FIELD` umumnya diisi dengan `author`, `year`, `title`, dll.
- `ISIAN_FIELD` diisi sesuai _field_ yang berkenaan. Tanda pembatasnya dapat menggunakan `{}` atau `""`.

## _Entry_ BibTeX

Diperoleh dari https://www.bibtex.com/e/entry-types/, _entry_ jenis pustaka BibTeX yang tersedia di antaranya:

### `@article`
  
Sebuah artikel dari jurnal, majalah, koran, atau terbitan berkala.

**Wajib Ada**: `author`, `title`, `journal`, `year`

**Opsional**: `volume`, `number`, `pages`, `month`, `doi`, `url`, `urldate`

```bibtex
@article{CitekeyArticle,
  author   = "P. J. Cohen",
  title    = "The independence of the continuum hypothesis",
  journal  = "Proceedings of the National Academy of Sciences",
  year     = 1963,
  volume   = "50",
  number   = "6",
  pages    = "1143--1148",
}
```

> Cohen, P. J. (1963). The independence of the continuum hypothesis. _Proceedings of the National Academy of Sciences, 50_(6), 1143–1148.

### `@book`
  
Sebuah buku yang penerbitnya dapat diidentifikasi.

**Wajib ada**: `author`/`editor`, `title`, `publisher`, `year`

**Opsional**: `volume`, `series`, `address`, `edition`, `isbn`, `urldate`, `url`

```bibtex
@book{CitekeyBook,
  author    = "Leonard Susskind and George Hrabovsky",
  title     = "Classical mechanics: the theoretical minimum",
  publisher = "Penguin Random House",
  address   = "New York, NY",
  year      = 2014
}
```

> Susskind, L., & Hrabovsky, G. (2014). _Classical mechanics: the theoretical minimum_. New York, NY: Penguin Random House.

### `@booklet`

Sebuah karya cetak yang dijilid, tetapi tidak memiliki penerbit atau lembaga pendukung yang dapat diidentifikasi.

**Wajib Ada**: `title`

**Opsional**: `author`, `howpublished`, `address`, `month`, `year`, `note`

```bibtex
@booklet{CitekeyBooklet,
  title        = "Canoe tours in {S}weden",
  author       = "Maria Swetla", 
  howpublished = "Distributed at the Stockholm Tourist Office",
  month        = jul,
  year         = 2015
}
```

> Swetla, M. (2015). _Canoe tours in Sweden_.

### `@inbook`
  
Sebuah bagian, seperti bab, atau rentang halaman dalam buku.

**Wajib Ada**: `author`/`editor`, `title`, `chapter`/`pages`, `publisher`, `year`

**Opsional**: `volume`, `series`, `address`, `edition`, `month`

```bibtex
@inbook{CitekeyInbook,
  author    = "Lisa A. Urry and Michael L. Cain and Steven A. Wasserman and Peter V. Minorsky and Jane B. Reece",
  title     = "Photosynthesis",
  booktitle = "Campbell Biology",
  year      = "2016",
  publisher = "Pearson",
  address   = "New York, NY",
  pages     = "187--221"
}
```

> Urry, L. A., Cain, M. L., Wasserman, S. A., Minorsky, P. V., & Reece, J. B. (2016). Photosynthesis. In _Campbell Biology_ (pp. 187–221). New York, NY: Pearson.

### `@incollection`

Bagian berjudul dalam sebuah buku. Misalnya, cerita pendek dalam kumpulan cerita pendek yang membentuk buku tersebut.

**Wajib Ada**: `author`, `title`, `booktitle`, `publisher`, `year`

**Opsional**: `editor`, `volume`, `series`, `type`, `chapter`, `pages`, `address`, `edition`

```bibtex
@incollection{CitekeyIncollection,
  author    = "Shapiro, Howard M.",
  editor    = "Hawley, Teresa S. and Hawley, Robert G.",
  title     = "Flow Cytometry: The Glass Is Half Full",
  booktitle = "Flow Cytometry Protocols",
  year      = 2018,
  publisher = "Springer",
  address   = "New York, NY",
  pages     = "1--10"
}
```

> Shapiro, H. M. (2018). Flow Cytometry: The Glass Is Half Full. In T. S. Hawley & R. G. Hawley (Eds), _Flow Cytometry Protocols_ (pp. 1–10). New York, NY: Springer.

### `@proceedings`

Prosiding konferensi.

**Wajib Ada**: `title`, `year`

**Opsional**: `editor`, `volume`, `series`, `address`, `month`, `publisher`, `organization`

```bibtex
@proceedings{CitekeyProceedings,
  editor    = "Susan Stepney and Sergey Verlan",
  title     = "Proceedings of the 17th International Conference on Computation and Natural Computation, Fontainebleau, France",
  series    = "Lecture Notes in Computer Science",
  volume    = "10867",
  publisher = "Springer",
  address   = "Cham, Switzerland",
  year      = 2018
}
```

> Stepney, S., & Verlan, S. (Eds). (2018). _Proceedings of the 17th International Conference on Computation and Natural Computation, Fontainebleau, France_. Cham, Switzerland: Springer.

### `@conference` / `@inproceedings`

  Artikel yang telah dimasukkan ke dalam prosiding konferensi dan diterbitkan dalam prosiding konferensi. Istilah “konferensi” dan “inproceedings” sama. `@conference` bisa dipakai agar tetap kompatibel dengan Scribe.

**Wajib Ada**: `author`, `title`, `booktitle`, `year`

**Opsional**: `editor`, `volume`, `series`, `pages`, `address`, `month`, `organization`, `publisher`

```bibtex
@inproceedings{CitekeyInproceedings,
  author    = "Holleis, Paul and Wagner, Matthias and Koolwaaij, Johan",
  title     = "Studying mobile context-aware social services in the wild",
  booktitle = "Proc. of the 6th Nordic Conf. on Human-Computer Interaction",
  series    = "NordiCHI",
  year      = 2010,
  pages     = "207--216",
  publisher = "ACM",
  address   = "New York, NY"
}
```

> Holleis, P., Wagner, M., & Koolwaaij, J. (2010). Studying mobile context-aware social services in the wild. _Proc. of the 6th Nordic Conf. on Human-Computer Interaction_, 207–216. New York, NY: ACM.

### `@manual`

Panduan untuk mesin atau perangkat lunak, seperti yang disertakan saat pembelian untuk menjelaskan cara pengoperasian kepada pemilik baru.

**Wajib Ada**: `title`

**Opsional**: `author`, `organization`, `address`, `edition`, `month`, `year`, `note`

```bibtex
@manual{CitekeyManual,
  title        = "{R}: A Language and Environment for Statistical Computing",
  author       = "{R Core Team}",
  organization = "R Foundation for Statistical Computing",
  address      = "Vienna, Austria",
  year         = 2018
}
```

> R Core Team. (2018). _R: A Language and Environment for Statistical Computing_. Vienna, Austria: R Foundation for Statistical Computing.

### `@techreport`

Laporan yang diterbitkan oleh institusi, seperti laporan dari sekolah, organisasi pemerintah, organisasi, atau perusahaan. _Tech report_ juga sering digunakan untuk _white paper_ dan _working paper_.

**Wajib Ada**: `author`, `title`, `institution`, `year`

**Opsional**: `type` (misal: “Skripsi”, “Tugas Akhir”, “Laporan Praktik”), `number`, `address`, `month`, `note`

```bibtex
@techreport{CitekeyTechreport,
  title       = "{W}asatch {S}olar {P}roject Final Report",
  author      = "Bennett, Vicki and Bowman, Kate and Wright, Sarah",
  institution = "Salt Lake City Corporation",
  address     = "Salt Lake City, UT",
  number      = "DOE-SLC-6903-1",
  year        = 2018,
  month       = sep
}
```

> Bennett, V., Bowman, K., & Wright, S. (2018). _Wasatch Solar Project Final Report_. Salt Lake City, UT: Salt Lake City Corporation.

### `@mastersthesis`

Tesis atau karya tulis yang ditulis untuk gelar Magister (_Master_).

**Wajib Ada**: `author`, `title`, `school`, `year`

**Opsional**: `type`, `address`, `month`, `note`

```bibtex
@mastersthesis{CitekeyMastersthesis,
  author  = "Jian Tang",
  title   = "Spin structure of the nucleon in the asymptotic limit",
  school  = "Massachusetts Institute of Technology",
  year    = 1996,
  address = "Cambridge, MA",
  month   = sep
}
```

> Tang, J. (1996). _Spin structure of the nucleon in the asymptotic limit_ (Master’s thesis). Massachusetts Institute of Technology, Cambridge, MA.

### `@phdthesis`

Tesis atau karya tulis yang ditulis untuk gelar PhD maupun Doktor.

**Wajib Ada**: `author`, `title`, `school`, `year`

**Opsional**: `type`, `address`, `month`, `note`

```bibtex
@phdthesis{CitekeyPhdthesis,
  author  = "Rempel, Robert Charles",
  title   = "Relaxation Effects for Coupled Nuclear Spins",
  school  = "Stanford University",
  address = "Stanford, CA",
  year    = 1956,
  month   = jun
}
```

> Rempel, R. C. (1956). _Relaxation Effects for Coupled Nuclear Spins_ (Doctoral dissertation). Stanford University, Stanford, CA.

### `@misc`

Digunakan jika _entry_ lain tidak sesuai dengan sumber. Biasanya digunakan untuk mengutip halaman _web_, tetapi bisa dipakai untuk apa saja, mulai dari _slide_ presentasi hingga catatan pribadi.

```bibtex
@misc{CitekeyMisc,
  title        = "Pluto: The 'Other' Red Planet",
  author       = "{NASA}",
  url          = "https://www.nasa.gov/nh/pluto-the-other-red-planet",
  year         = 2015,
  urldate      = "December 6, 2018"
}
```

> NASA. (2015). _Pluto: The ‘Other’ Red Planet_. Retrieved December 6, 2018, from https://www.nasa.gov/nh/pluto-the-other-red-planet

### `@unpublished`

Dokumen yang belum diterbitkan secara resmi, seperti draf makalah atau naskah yang sedang disiapkan.

**Wajib Ada**: `author`, `title`, `note`

**Opsional**: `month`, `year`

```bibtex
@unpublished{CitekeyUnpublished,
  author = "Mohinder Suresh",
  title  = "Evolution: a revised theory",
  year   = 2006
}
```

> Suresh, M. (2006). _Evolution: a revised theory_.


## _Entry_ BibLaTeX

Beberapa gaya di atas (APA 7 dan IEEE bersamaan `biblatex`) menggunakan BibLaTeX, yang memiliki sejumlah _entry_ berbeda dari BibTeX klasik. Sebagian besar _entry_ BibTeX tetap dikenali BibLaTeX dengan nama yang sama (`@article`, `@book`, `@booklet`, `@inbook`, `@incollection`, `@proceedings`, `@inproceedings`, `@manual`, `@misc`, `@unpublished`), namun ada beberapa _entry_ yang **berganti nama** atau **digabung**. Tabel berikut merangkum bagian yang berbeda saja.

| _Entry_ BibTeX | Padanan BibLaTeX | Keterangan |
| --- | --- | --- |
| `@techreport` | `@report` | Nama _entry_ berganti. _Field_ `institution` tetap dipakai; `type` dapat diisi jenis laporan seperti sebelumnya. |
| `@mastersthesis` | `@thesis` dengan `type={mathesis}` | Kedua jenis tesis digabung menjadi satu _entry_ `@thesis`, dibedakan lewat _field_ `type`. |
| `@phdthesis` | `@thesis` dengan `type={phdthesis}` | Sama seperti di atas, gunakan `type={phdthesis}`. |
| _(tidak ada di BibTeX klasik)_ | `@online` | BibLaTeX menyediakan _entry_ khusus untuk sumber daring, sehingga situs _web_ tidak perlu lagi "dipaksakan" ke dalam `@misc`. |

### `@report`

**Wajib Ada**: `author`, `title`, `type`, `institution`, `year`/`date`

**Opsional**: `number`, `location`, `month`, `note`

```bibtex
@report{CitekeyReport,
  author      = {Bennett, Vicki and Bowman, Kate and Wright, Sarah},
  title       = {Wasatch Solar Project Final Report},
  type        = {techreport},
  institution = {Salt Lake City Corporation},
  location    = {Salt Lake City, UT},
  number      = {DOE-SLC-6903-1},
  date        = {2018-09}
}
```

> Bennett, V., Bowman, K., & Wright, S. (2018). _Wasatch Solar Project Final Report_. Salt Lake City, UT: Salt Lake City Corporation.

### `@thesis`

**Wajib Ada**: `author`, `title`, `type`, `institution`, `year`/`date`

**Opsional**: `location`, `note`

`type` diisi salah satu dari: `mathesis` (tesis magister), `phdthesis` (disertasi doktor), atau teks bebas seperti `{Skripsi sarjana tidak diterbitkan}` jika kebutuhannya berbeda.

```bibtex
@thesis{sitinjak2006:analisis-saham,
  author      = {Sitinjak, Mula Pandapotan},
  title       = {Analisis Faktor yang Memengaruhi Harga Saham Industri Perbankan di {B}ursa {E}fek {J}akarta},
  type        = {mathesis},
  institution = {Universitas Terbuka},
  date        = {2006}
}
```

> Sitinjak, M. P. (2006). _Analisis faktor yang memengaruhi harga saham industri perbankan di Bursa Efek Jakarta_ (Tesis magister). Universitas Terbuka.

```bibtex
@thesis{dwipayana2017:parkir,
  author      = {Dwipayana, I Made Murti Wangsa},
  title       = {Analisis Karakteristik dan Kebutuhan Parkir di Kawasan Pariwisata {ITDC} {N}usa {D}ua},
  type        = {Skripsi sarjana tidak diterbitkan},
  institution = {Universitas Udayana},
  date        = {2017}
}
```

> Dwipayana, I. M. M. W. (2017). _Analisis karakteristik dan kebutuhan parkir di kawasan pariwisata ITDC Nusa Dua_ (Skripsi sarjana tidak diterbitkan). Universitas Udayana.

### `@online`

**Wajib Ada**: `author`/`editor` (jika ada), `title`, `year`/`date`, `url`

**Opsional**: `urldate`, `note`

```bibtex
@online{soekatno-2021:konjungsi-dimana,
  author  = {Soekatno, Revi},
  title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
  date    = {2021-05-11},
  url     = {https://qr.ae/p2iXdi},
  urldate = {2025-09-14}
}
```

> Soekatno, R. (2021, May 11). _Bagaimana penggunaan kata penghubung "di mana"? Apakah ini baku?_. Retrieved September 14, 2025, from https://qr.ae/p2iXdi


## _Field_ BibTeX

| Field          | Kewajiban   | Keterangan                                     |
| -------------- | ----------- | ---------------------------------------------- |
| `author`       | Wajib Ada   | Orang/pihak yang menulis karya.                |
| `editor`       | Wajib Ada   | Orang/pihak yang menyunting (edit) karya.      |
| `title`        | Wajib Ada   | Nama/judul karya tulisan.                      |
| `year`         | Wajib Ada   | Tahun terbit.                                  |
| `booktitle`    | Opsional    | Nama/judul buku yang menyimpan karya tulis ini |
| `type`         | Opsional    | Jenis karya (untuk pilihan jenis tesis).       |
| `publisher`    | Opsional    | Penerbit.                                      |
| `address`      | Opsional    | Alamat penerbit.                               |
| `organization` | Opsional    | Organisasi.                                    |
| `school`       | Opsional    | Sekolah/kampus.                                |
| `volume`       | Opsional    | Volume/seri/jilid.                             |
| `number`       | Opsional    | Nomor setelah keterangan volume/seri/jilid.    |
| `pages`        | Opsional    | Nomor halaman/rentang halaman.                 |
| `series`       | Opsional    | Nama seri/kumpulan karya tulis                 |
| `edition`      | Opsional    | Edisi karya tulis                              |
| `month`        | Opsional    | Bulan terbit.                                  |
| `day`          | Opsional    | Hari (tanggal) terbit.                         |
| `note`         | Opsional    | Informasi tambahan.                            |
| `howpublished` | Opsional    | Cara karya tulis dipublikasikan                |
| `doi`          | Non-standar | _Digital Object Identifier_ (DOI).             |
| `issn`         | Non-standar | _International Standard Serial Number_ (ISSN). |
| `isbn`         | Non-standar | _International Standard Book Number_ (ISBN).   |
| `urldate`      | Non-standar | Tanggal akses.                                 |
| `url`          | Non-standar | _Link_ URL.                                    |

## Padanan _Field_ BibTeX ke BibLaTeX

Beberapa _field_ berganti nama saat berpindah dari BibTeX ke BibLaTeX. Tabel berikut hanya mencakup _field_ yang berbeda. _Field_ lain seperti `author`, `title`, `editor`, `publisher`, `volume`, `number`, `pages`, `series`, `edition`, `note`, `url`, `doi`, `isbn`, `issn` tetap memakai nama yang sama.

| _Field_ BibTeX | Padanan BibLaTeX | Keterangan |
| --- | --- | --- |
| `year` + `month` + `day` | `date` | Digabung jadi satu _field_ berformat ISO `date={YYYY-MM-DD}`, `date={YYYY-MM}`, atau `date={YYYY}`. Boleh tetap menulis `year`/`month`/`day` terpisah jika lebih nyaman. BibLaTeX masih mengenalinya, namun `date` lebih disarankan karena mendukung rentang tanggal (`date={2020/2021}`). |
| `address` | `location` | Nama _field_ berganti; isian dan cara penulisannya sama persis. |
| `journal` | `journaltitle` | Nama _field_ berganti; isian dan cara penulisannya sama persis. |
| `school` | `institution` | Berlaku khusus untuk _entry_ `@thesis` (padanan `@mastersthesis`/`@phdthesis`). |
| `urldate` | `urldate` | Tetap sama namanya, namun format tanggal mengikuti aturan `date` (ISO), misalnya `urldate={2025-09-14}` alih-alih `urldate={September 14, 2025}`. |

> [!NOTE]
> _Field_ dengan nama sama (`author`, `title`, dst.) tetap mengikuti aturan pengisian yang telah dijelaskan di bagian **Contoh Isian _Field_** sebelumnya, misalnya cara menulis nama lembaga dengan `{{}}` atau menjaga huruf kapital judul dengan `{}` tetap berlaku sama persis di BibLaTeX.

## Contoh Isian _Field_

Sebagian besar _field_ dapat diisi dengan teks biasa. Contoh yang dibahas di bawah ini hanyalah _field_ yang:
- dapat mengubah tampilan teks, seperti penukaran posisi nama lengkap atau standar APA otomatis yang membuat judulnya menjadi _sentence case_.
- perlu ditulis dengan format yang sesuai.

### _Author_

Nama lengkap penulis dalam APA biasanya diawali dengan nama belakang, lalu singkatan dari bagian nama depan ke bagian nama belakang.

> [!CAUTION]
> Jangan masukkan gelar (S.Pd., M.Sc., dsb.) ke dalam field `author`. Cukup nama asli saja.

Untuk penulis satu orang, Anda cukup tuliskan nama lengkapnya seperti biasa.

```bibtex
author={Muhammad Bagas Setiawan}
```
> Setiawan, M. B.

Untuk penulis yang lebih dari satu orang, pisahkan dengan `and` di antara penulis-penulisnya.

```bibtex
author={Muhammad Bagas Setiawan and Faeda Iswanda and Ikhwan and ...seterusnya}
```

> Setiawan, M. B., Iswanda, F., Ikhwan, ...

Jika penulisnya merupakan lembaga, organisasi, atau institusi, gunakan `{}` dua kali menjadi `{{}}` sehingga nama _author_ tidak disingkat secara otomatis.

```bibtex
author={{Badan Pendidikan Nasional Indonesia}}
```

> Badan Pendidikan Nasional Indonesia

### _Year_

Tahun terbit dapat ditulis seperti `year={2026}`, namun cara yang lebih disarankan adalah langsung menggunakan angka seperti `year=2026`

### _Month_

Bulan terbitnya tulisan dapat ditulis dengan kode 3 huruf seperti jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec.

```bibtex
month=feb
```

> February

> Februari

Cara lain untuk menulis nama bulan adalah dengan membuat `{}` lalu diisikan dengan nama bulan sesuai bahasa yang Anda gunakan.

```bibtex
month={February}
```

> February

```bibtex
month={Februari}
```

> Februari

### _Day_

Hari (tanggal) terbit dapat ditulis seperti `day={12}`, namum lebih disarankan untuk ditulis seperti `day=12`.

### _Title_ dan _BookTitle_

Judul dalam APA biasanya akan tampil dengan _sentence case_ (huruf kapital hanya di awal kalimat).

```bibtex
title={Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka}
```

> Sosialisasi penulisan latex bagi mahasiswa universitas terbuka

Untuk menjaga sebagian teks agar tetap seperti teks asli, bungkuslah dengan `{}`.

```bibtex
title={Sosialisasi Penulisan Dokumen {LaTeX} bagi Mahasiswa {U}niversitas {T}erbuka}
````

> Sosialisasi penulisan dokumen LaTeX bagi mahasiswa Universitas Terbuka

Untuk memaksa agar judulnya sama seperti teks asli, gunakan `{}` dua kali menjadi `{{}}`.

```bibtex
title={{Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka}}
```

> Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka

### _Edition_

Edisi biasanya hanya perlu ditulis dengan angka. Untuk edisi yang bertuliskan 3, Third, atau Ketiga, cukup tuliskan seperti `edition=3` atau `edition={3rd}`.

Untuk edisi revisi, tuliskan menjadi `edition={Rev}`, `edition={Revisi}`, atau `edition={Revision}`. Demikian juga untuk edisi keterangan lainnya hanya perlu ditulis seperti teks biasa.

### _Pages_

Halaman dapat berupa nomor/kode dan rentang halaman. Dalam APA, rentang/_range_ menggunakan tanda _en-dash_ `--`, yang artinya Anda harus menuliskannya seperti `pages={253--310}`.

### _DOI_

DOI dipakai sebagai identitas sumber acuan yang diakui secara internasional. _Link_ DOI umumnya berformat seperti `https://doi.org/10.90u8189` --- Anda hanya perlu memasukkan bagian `10.90u8189` saja.

```bibtex
doi={10.90u8189}
```

> doi:10.90u8189

### _URL Date_

Tanggal akses biasanya dicantumkan di dalam kalimat `Diakses ...` atau `Retrieved ...`. Dalam APA, format tanggal yang digunakan adalah `BULAN HARI, TAHUN`.

```bibtex
urldate={Februari 1, 2026}
```

```bibtex
urldate={February 1, 2026}
```

### _URL_

_Link URL_ dipakai saat tidak ada identitas sumber acuan selain DOI. URL hanya perlu diisi dengan _link_ seperti biasa.

```bibtex
url={https://pustaka.ut.ac.id/lib/mkwi4560-panduan-mata-kuliah-karya-ilmiah-program-sarjana-dan-diploma-iv-universitas-terbuka/}
```

> Diakses dari https://pustaka.ut.ac.id/lib/mkwi4560-panduan-mata-kuliah-karya-ilmiah-program-sarjana-dan-diploma-iv-universitas-terbuka/

> Retrieved from https://pustaka.ut.ac.id/lib/mkwi4560-panduan-mata-kuliah-karya-ilmiah-program-sarjana-dan-diploma-iv-universitas-terbuka/

Bila dikaitkan dengan contoh _URL Date_ sebelumnya, maka hasilnya akan menjadi:

> Diakses Februari 1, 2026, dari https://pustaka.ut.ac.id/lib/mkwi4560-panduan-mata-kuliah-karya-ilmiah-program-sarjana-dan-diploma-iv-universitas-terbuka/

> Retrieved February 1, 2026, from https://pustaka.ut.ac.id/lib/mkwi4560-panduan-mata-kuliah-karya-ilmiah-program-sarjana-dan-diploma-iv-universitas-terbuka/



<br><br><br><br><br>
<h1 align="center">Mengelola Daftar Pustaka Bib</h1>

## Memperoleh Kode dari _Reference Manager_

Cara yang cukup mudah adalah menggunakan aplikasi seperti Zotero, Mendeley, atau EndNote. Pada dasarnya, semua aplikasi tersebut dapat menyediakan BibTeX untuk sumber pustaka yang Anda tambahkan. _Reference manager_ yang disarankan untuk LaTeX biasanya adalah Zotero karena kode `bib`-nya lebih mudah diambil dan Anda bisa memasang _plugin_ Better Bibtex agar Zotero dapat langsung mengatur data pustaka di `reference.bib`.

Langkah untuk memperoleh kode Bib dari pustaka/referensi biasanya seperti ini:

1. Pilih referensi yang Anda inginkan.
2. Klik kanan atau gunakan menu Export.
3. Pilih format BibTeX (.bib).
4. Salin kodenya ke dalam _file_ `reference.bib`.

> [!NOTE]
> Sebagian aplikasi _reference manager_ akan menambahkan `file` di dalam kodenya seperti ini.
> 
> ```
> @article{amin1993Jump,
>     ....
>     publisher = {{[American Finance Association, Wiley]}},
>     issn = {0022-1082},
>     doi = {10.2307/2329069},
>     annotation = {ZSCC: 0000519},
>     file = {C\:\\Alex\\Desktop\\Thesis\\Put\\Reference\\ref\\[1993][Amin]Jump Diffusion Option Valuation in Discrete Time.pdf}
> }
> ```
> 
> Buanglah baris `file` tersebut. Bagian `file` tidak akan berguna setelah dokumennya di-_compile_.


## Memperoleh Kode dari Sumber Publikasi

Hampir semua penyedia jurnal (seperti Google Scholar, IEEE, ScienceDirect, ZoteroBib, doi2bib, Bibsonomy, BibTeX Search, Amazon, Nelson Beebe's collection, Citebay, SemanticScholar, ottobib, atau lainnya) menyediakan tombol _"Cite"_ yang berisi salinan sitasi dengan berbagai _style_ dan juga BibTeX. 

Carilah opsi BibTeX untuk mendapatkan kode yang siap pakai, kemudian _paste_ ke dalam _file_ `reference.bib`. Bagi yang menggunakan BibLaTeX namun tidak menemukan kode untuk BibLaTeX, pakai saja kode BibTeX dan sesuaikan sedikit pada _entry_ dan _field_-nya seperti yang sudah dijelaskan dalam [_Entry_ BibLaTeX](#entry-biblatex) dan [Padanan _Field_ BibTeX ke BibLaTeX](#padanan-field-bibtex-ke-biblatex).

> [!NOTE]
> Harap periksa lagi kode yang Anda peroleh dari penyedia sumber referensinya. Beberapa di antaranya mungkin tidak memiliki kode BibTeX yang seharusnya, entah itu salah _entry_, kurang lengkap, maupun isian _field_-nya yang tidak beres.


## Menulis Secara Manual

Ada kalanya Anda perlu sedikit memahami penulisan kode BibTeX secara manual, baik untuk menulisnya sendiri maupun untuk memperbaiki isian yang tidak lengkap dari sumber kodenya. Contoh-contohnya bisa dilihat di bawah ini.

> [!NOTE]
> Hasil berbahasa Inggris/Indonesia pada beberapa contoh BibLaTeX di bawah ini diatur lewat setelan bahasa `babel` di `main.tex`, bukan `biblang` (yang khusus BibTeX). Lihat lagi [Bahasa Gaya Selingkung Sitasi & Referensi](#bahasa-gaya-selingkung-sitasi--referensi) untuk detailnya.

### _Buku (Keseluruhan dan Sebagian)_

Pustaka satu keseluruhan buku menggunakan _entry_ `@book`, sedangkan pustaka sebagian isi buku dapat menggunakan `@inbook` atau `@incollection`.

Anda dapat menggunakan `@book` untuk setiap karya terbitan lengkap yang memiliki penerbit jelas. Dalam kebanyakan kasus, cukup isikan saja _field_ `author`, `title`, `year`, `publisher`, dan `address` agar BibTeX dapat menghasilkan kutipan yang benar. 

Jika memakai isi dalam buku (`@inbook`/`@incollection`), _field_-sama saja, tapi pakailah `title` untuk mengisi judul bab/bagian, kemudian tambahkan `booktitle` yang diisi dengan judul bukunya.

> [!NOTE]
> Untuk mengutip sebagian buku (satu bab/bagian saja) pada gaya selingkung referensi IEEE, gantilah _entry_ `@inbook` dengan `@incollection`.

#### Format Sesuai LaTeX (Disarankan)

**Contoh BibTeX**

```bibtex
@book{yunus-2022:panduan-matkul-karil,
    author    = {Mohamad Yunus and Kartono and Tuti Purwaningsih and Siti Aisyah and Dewi Juliah Ratnaningsih and Pepi Rospina and Inggit Winarni and Nang Budianto},
    year      = 2022,
    title     = {Panduan Mata Kuliah Karya Ilmiah Program Sarjana dan Diploma {IV} {U}niversitas {T}erbuka},
    address   = {Tangerang Selatan},
    publisher = {Universitas Terbuka}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@book` (tidak berganti nama), namun `year` bisa diganti `date` dan `address` diganti `location` mengikuti [tabel padanan _field_](#padanan-field-bibtex-ke-biblatex) sebelumnya.

```bibtex
@book{yunus-2022:panduan-matkul-karil,
    author    = {Mohamad Yunus and Kartono and Tuti Purwaningsih and Siti Aisyah and Dewi Juliah Ratnaningsih and Pepi Rospina and Inggit Winarni and Nang Budianto},
    date      = 2022,
    title     = {Panduan Mata Kuliah Karya Ilmiah Program Sarjana dan Diploma {IV} {U}niversitas {T}erbuka},
    location  = {Tangerang Selatan},
    publisher = {Universitas Terbuka}

}
```

**Hasil**

> Yunus, M., Kartono, Purwaningsih, T., Aisyah, S., Ratnaningsih, D. J., Rospina, P., … Budianto, N. (2022). _Panduan mata kuliah karya ilmiah program sarjana dan diploma IV Universitas Terbuka_. Tangerang Selatan: Universitas Terbuka.

#### Format yang Menyesuaikan Pedoman Karya Tulis Universitas Terbuka (APA) ![MKWI4560](https://img.shields.io/badge/MKWI4560-p?style=flat-square&logo=bookstack&logoColor=white&color=blue)

Format pedoman UT tidak bertentangan dengan format LaTeX/Bib di atas. Anda dapat menggunakannya sesuai dengan informasi yang perlu diisi saja, misalnya `author`, `year`/`date`, `title`, `edition`, `address`/`location`, dan `publisher`. Beberapa contohnya dapat dilihat di bawah ini.

<details>
<summary>Orang sebagai penulis</summary>

**Contoh BibTeX**

```bibtex
@book{arikunto20:prosedur-penelitian,
    author    = {Arikunto, S},
    year      = 2010,
    title     = {Prosedur Penelitian: Suatu Pendekatan Praktik},
    publisher = {Rineke Cipta}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@book` (tidak berganti nama), namun `year` bisa diganti `date` dan `address` diganti `location` mengikuti [tabel padanan _field_](#padanan-field-bibtex-ke-biblatex) sebelumnya.

```bibtex
@book{arikunto20:prosedur-penelitian,
    author    = {Arikunto, S},
    date      = 2010,
    title     = {Prosedur Penelitian: Suatu Pendekatan Praktik},
    publisher = {Rineke Cipta}
}
```

**Contoh Hasil**

> Arikunto, S. (2010). _Prosedur peenlitian: Suatu pendekatan praktik_. Rineke Cipta.
</details>

<details>
<summary>Lembaga sebagai Penulis</summary>

**Contoh BibTeX**

```bibtex
@book{jendral-pendidikan-tinggi1999,
    author    = {{Direktorat Jenderal Pendidikan Tinggi}},
    year      = 1999,
    title     = {Program Pengembangan Pendidikan di Perguruan Tinggi: Kerangka Acuan Kerja},
    publisher = {{Direktorat Jenderal Pendidikan Tinggi, Departemen Pendidikan Nasional}}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@book` (tidak berganti nama), namun `year` bisa diganti `date` dan `address` diganti `location` mengikuti [tabel padanan _field_](#padanan-field-bibtex-ke-biblatex) sebelumnya.

```bibtex
@book{jendral-pendidikan-tinggi1999,
    author    = {{Direktorat Jenderal Pendidikan Tinggi}},
    date      = 1999,
    title     = {Program Pengembangan Pendidikan di Perguruan Tinggi: Kerangka Acuan Kerja},
    publisher = {{Direktorat Jenderal Pendidikan Tinggi, Departemen Pendidikan Nasional}}
}
```

**Hasil**

> Direktorat Jenderal Pendidikan Tinggi. (1999). _Program pengembangan pendidikan di perguruan tinggi: Kerangka acuan kerja_. Direktorat Jenderal Pendidikan Tinggi, Departemen Pendidikan Nasional.
</details>

<details>
<summary>Mengutip Satu Bab/Bagian dalam Buku</summary>

**Contoh BibTeX**

```bibtex
@inbook{nizam2020:potret,
    author    = {Nizam},
    editor    = {Belawati and Nizam},
    year      = 2020,
    title     = {Potret Transformasi Digital: Mendadak Daring},
    booktitle = {Potret Pendidikan Tinggi di Masa Covid-19},
    pages     = {15--30},
    publisher = {Direktorat Jenderal Pendidikan Tinggi, Kementerian Pendidikan dan Kebudayaan Republik Indonesia}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@inbook`. Selain `date` menggantikan `year`, tidak ada perubahan lain.

```bibtex
@inbook{nizam2020:potret,
    author    = {Nizam},
    editor    = {Belawati and Nizam},
    date      = 2020,
    title     = {Potret Transformasi Digital: Mendadak Daring},
    booktitle = {Potret Pendidikan Tinggi di Masa Covid-19},
    pages     = {15--30},
    publisher = {Direktorat Jenderal Pendidikan Tinggi, Kementerian Pendidikan dan Kebudayaan Republik Indonesia}
}
```

**Hasil**

_Bahasa Inggris

> Nizam. (2020). Potret transformasi digital: Mendadak daring. In Belawati & Nizam (Eds.), _Potret pendidikan tinggi di masa covid-19_ (pp. 15–30). Direktorat Jenderal Pendidikan Tinggi, Kementerian Pendidikan dan Kebudayaan Republik Indonesia.

_Bahasa Campuran_

> Nizam. (2020). Potret transformasi digital: Mendadak daring. Dalam Belawati & Nizam (Eds.), _Potret pendidikan tinggi di masa covid-19_ (hlm. 15–30). Direktorat Jenderal Pendidikan Tinggi, Kementerian Pendidikan dan Kebudayaan Republik Indonesia.

_Bahasa Indonesia_

> Nizam. (2020). Potret transformasi digital: Mendadak daring. Dalam Belawati & Nizam (Penyunt.), _Potret pendidikan tinggi di masa covid-19_ (hlm. 15–30). Direktorat Jenderal Pendidikan Tinggi, Kementerian Pendidikan dan Kebudayaan Republik Indonesia.
</details>


### _Artikel Ilmiah (Diterbitkan dalam Jurnal)_

Artikel ilmiah yang telah terbit di dalam jurnal menggunakan _entry_ `@article`. Anda dapat memakai `@article` untuk artikel dari jurnal, majalah, koran, atau terbitan berkala.

Format pedoman UT tidak bertentangan dengan format LaTeX/Bib ini. Anda dapat menggunakannya sesuai dengan informasi yang perlu saja, misalnya `author`, `year`/`date`, `title`, `journal`/`journaltitle`, `volume`, `number`, `pages`, dan `doi`.
  
**Contoh BibTeX**

```bibtex
@article{fitriani-2024:pelatihan-latex,
    author  = {Fitriani and Ahmad Faisol and Aang Nuryaman and Dian Kurniasari and Bernadhita Herindri Samodera Utami},
    year    = 2024,
    title   = {Pelatihan {LaTeX} Menggunakan {O}verleaf untuk Meningkatkan Kemampuan Penulisan Karya Ilmiah bagi Dosen di {P}ringsewu},
    journal = {Jurnal Pengabdian Kepada Masyarakat TABIKPUN},
    volume  = 5,
    number  = 3,
    pages   = {251--258},
    doi     = {10.23960/jpkmt.v5i3.184}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@article`, namun `journal` diganti `journaltitle` dan `year` diganti `date`. Lihat pula [tabel padanan _field_ BibTeX ke BibLaTeX](#padanan-field-bibtex-ke-biblatex).

```bibtex
@article{fitriani-2024:pelatihan-latex,
    author      = {Fitriani and Ahmad Faisol and Aang Nuryaman and Dian Kurniasari and Bernadhita Herindri Samodera Utami},
    date        = 2024,
    title       = {Pelatihan {LaTeX} Menggunakan {O}verleaf untuk Meningkatkan Kemampuan Penulisan Karya Ilmiah bagi Dosen di {P}ringsewu},
    journaltitle = {Jurnal Pengabdian Kepada Masyarakat TABIKPUN},
    volume      = 5,
    number      = 3,
    pages       = {251--258},
    doi         = {10.23960/jpkmt.v5i3.184}
}
```

**Hasil**

> Fitriani, Faisol, A., Nuryaman, A., Kurniasari, D., & Utami, B. H. S. (2024). Pelatihan LaTeX menggunakan Overleaf untuk meningkatkan kemampuan penulisan karya ilmiah bagi dosen di Pringsewu. _Jurnal Pengabdian Kepada Masyarakat TABIKPUN, 5_(3), 251–258. doi: 10.23960/jpkmt.v5i3.184


### _Majalah_

Majalah masih termasuk dalam kategori artikel. Anda dapat menggunakan _entry_ `@article` dengan format yang masih sama seperti sebelumnya, dengan tambahan informasi `month` dan `day` (atau `date={YYYY-MM-DD}` di BibLaTeX) sebagai pelengkap. Format penulisan daftar pustaka dari pedoman UT tidak bertentangan dengan format LaTeX/Bib.

**Contoh BibTeX**

```bibtex
@article{risalah2025:pajak-sengsara,
    author  = {Jeje Zaenudin},
    year    = 2025,
    month   = sep,
    day     = 1,
    title   = {Pajak Negara Bikin Rakyat Sengsara},
    journal = {Risalah},
    volume  = 63,
    pages   = {45--61}
}
```

**Contoh BibLaTeX**

`year`, `month`, dan `day` bisa digabung menjadi satu menggunakan `date` berformat ISO.

```bibtex
@article{risalah2025:pajak-sengsara,
    author       = {Jeje Zaenudin},
    date         = {2025-09-01},
    title        = {Pajak Negara Bikin Rakyat Sengsara},
    journaltitle = {Risalah},
    volume       = 63,
    pages        = {45--61}
}
```

**Hasil**

> Zaenudin, J. (2025, September 1). Pajak negara bikin rakyat sengsara. _Risalah, 63_, 45–61.


### _Berita atau Koran_

Berita atau koran masih termasuk dalam kategori artikel. Anda dapat menggunakan _entry_ `@article` dengan format yang masih sama seperti sebelumnya, dengan tambahan informasi `month`, `day`, `urldate`, dan `url` sebagai pelengkap. Format penulisan daftar pustaka dari pedoman UT tidak bertentangan dengan format LaTeX/Bib.

**Contoh BibTeX**

```bibtex
@article{stevanus2005:pemulihan-pendidikan,
    author  = {S. Stevanus},
    year    = 2005,
    month   = jan,
    day     = 8,
    title   = {Pemulihan Pendidikan Mulai dengan Penanganan Psikologis},
    journal = {Kompas}
}
```

**Contoh BibLaTeX**

```bibtex
@article{stevanus2005:pemulihan-pendidikan,
    author       = {S. Stevanus},
    date         = {2005-01-08},
    title        = {Pemulihan Pendidikan Mulai dengan Penanganan Psikologis},
    journaltitle = {Kompas}
}
```

**Hasil**

_Bahasa Inggris_

> Stevanus, S. (2005, January 8). Pemulihan pendidikan mulai dengan penanganan psikologis. _Kompas_.

_Bahasa Indonesia_

> Stevanus, S. (2005, Januari 8). Pemulihan pendidikan mulai dengan penanganan psikologis. _Kompas_.


### _Tesis Magister yang Tidak Dipublikasikan_

Tesis magister menggunakan _entry_ `@mastersthesis`.

> [!NOTE]
> Sebuah tesis, disertasi, atau skripsi dianggap tidak diterbitkan jika karya tersebut hanya tersedia di perpustakaan universitas atau repositori institusi tanpa melalui proses publikasi oleh penerbit komersial atau pers universitas formal.
> 
> **Ciri Utama**: Tersedia di repositori kampus (seperti _e-prints_), namun tidak memiliki nomor ISBN atau tidak dipasarkan secara luas oleh penerbit buku. Meskipun PDF-nya bisa diakses secara _online_, statusnya tetap _unpublished_ karena akses tersebut hanyalah bentuk arsip digital internal kampus.
> 
> Sedangkan tesis yang diterbitkan telah melalui proses penyuntingan dan diterbitkan sebagai buku oleh penerbit resmi (_publisher_) atau diterbitkan dalam seri monograf ilmiah yang memiliki jangkauan distribusi luas.
> 
> **Ciri Utama**: Memiliki ISBN, diterbitkan oleh perusahaan atau _Press_ Universitas tertentu, dan biasanya tersedia di toko buku atau pangkalan data. Bentuknya mungkin telah berubah menjadi artikel atau buku.

Format dari pedoman UT tidak bertentangan dengan format LaTeX/Bib.

**Contoh BibTeX**

```bibtex
@mastersthesis{sitinjak2006:analisis-saham,
    author = {Mula Pandapotan Sitinjak},
    year   = 2006,
    title  = {Analisis Faktor yang Memengaruhi Harga Saham Industri Perbankan di {B}ursa {E}fek {J}akarta},
    school = {Universitas Terbuka}
}
```

**Contoh BibLaTeX**

_Entry_ berganti dari `@mastersthesis` menjadi `@thesis` dengan `type={mathesis}`, dan `school` diganti `institution`.

```bibtex
@thesis{sitinjak2006:analisis-saham,
    author      = {Mula Pandapotan Sitinjak},
    type        = {mathesis},
    date        = 2006,
    title       = {Analisis Faktor yang Memengaruhi Harga Saham Industri Perbankan di {B}ursa {E}fek {J}akarta},
    institution = {Universitas Terbuka}
}
```

**Hasil**

_Bahasa Inggris_

> Sitinjak, M. P. (2006). _Analisis faktor yang memengaruhi harga saham industri perbankan
di Bursa Efek Jakarta_ (Unpublished master's thesis). Universitas Terbuka.

_Bahasa Indonesia_

> Sitinjak, M. P. (2006). _Analisis faktor yang memengaruhi harga saham industri perbankan
di Bursa Efek Jakarta_ (Tesis magister tidak diterbitkan). Universitas Terbuka.


### _Disertasi Doktor yang Tidak Dipublikasikan_

Disertasi doktor menggunakan _entry_ `@phdthesis`.

> [!NOTE]
> Sebuah tesis, disertasi, atau skripsi dianggap tidak diterbitkan jika karya tersebut hanya tersedia di perpustakaan universitas atau repositori institusi tanpa melalui proses publikasi oleh penerbit komersial atau pers universitas formal.
> 
> **Ciri Utama**: Tersedia di repositori kampus (seperti e-prints), namun tidak memiliki nomor ISBN atau tidak dipasarkan secara luas oleh penerbit buku. Meskipun PDF-nya bisa diakses secara _online_, statusnya tetap _unpublished_ karena akses tersebut hanyalah bentuk arsip digital internal kampus.
> 
> Sedangkan tesis yang diterbitkan telah melalui proses penyuntingan dan diterbitkan sebagai buku oleh penerbit resmi (_publisher_) atau diterbitkan dalam seri monograf ilmiah yang memiliki jangkauan distribusi luas.
> 
> **Ciri Utama**: Memiliki ISBN, diterbitkan oleh perusahaan seperti Springer, Elsevier, atau Press Universitas tertentu, dan biasanya tersedia di toko buku atau pangkalan data. Bentuknya mungkin telah berubah menjadi artikel atau buku.

Format dari pedoman UT tidak bertentangan dengan format LaTeX/Bib.

**Contoh BibTeX**

```bibtex
@phdthesis{rosana-2025:restorasi-lahan-gambut,
    author = {Elly Rosana and Pudji Muljono and Djuara P. Lubis and Anna Fatchiya},
    year   = 2025,
    title  = {Proses Dialog dan Aksi Kolektif dalam Kegiatan Restorasi Lahan Gambut di {S}umatera {S}elatan},
    school = {Institut Pertanian Bogor}
}
```

**Contoh BibLaTeX**

_Entry_ berganti dari `@phdthesis` menjadi `@thesis` dengan `type={phdthesis}`.

```bibtex
@thesis{rosana-2025:restorasi-lahan-gambut,
    author      = {Elly Rosana and Pudji Muljono and Djuara P. Lubis and Anna Fatchiya},
    type        = {phdthesis},
    date        = 2025,
    title       = {Proses Dialog dan Aksi Kolektif dalam Kegiatan Restorasi Lahan Gambut di {S}umatera {S}elatan},
    institution = {Institut Pertanian Bogor}
}
```

**Hasil**

_Bahasa Inggris_

> Rosana, E., Muljono, P., Lubis, D. P., & Fatchiya, A. (2025). _Proses dialog dan aksi kolektif dalam kegiatan restorasi lahan gambut di Sumatera Selatan_ (Unpublished doctoral dissertation). Institut Pertanian Bogor.

_Bahasa Indonesia_

> Rosana, E., Muljono, P., Lubis, D. P., & Fatchiya, A. (2025). P_roses dialog dan aksi kolektif dalam kegiatan restorasi lahan gambut di Sumatera Selatan_ (Disertasi doktor tidak diterbitkan). Institut Pertanian Bogor.


### _Skripsi, Makalah, atau Tugas Akhir yang Tidak Dipublikasikan_

Skripsi, makalah, atau tugas akhir umumnya tetap disebut sebagai _thesis_ dalam bahasa Inggris. _Entry_ yang digunakan adalah `@mastersthesis`, namun harus menambahkan _field_ `type`.

- Dalam bahasa Inggris, keterangan yang ditulis adalah `type={Unpublished bachelor's thesis}` untuk sarjana, `type={Unpublished diploma thesis}` untuk diploma.

- Dalam bahasa Indonesia:

  - Skripsi dapat diberi keterangan seperti `type={Skripsi tidak diterbitkan}`, `type={Skripsi sarjana tidak diterbitkan}`, `type={Skripsi diploma tidak diterbitkan}`, `type={Skripsi sarjana terapan tidak diterbitkan}`, atau lainnya.
  - Tugas Akhir dapat diberi keterangan seperti `type={Tugas akhir tidak diterbitkan}`, `type={Tugas akhir sarjana tidak diterbitkan}`, `type={Tugas akhir diploma tidak diterbitkan}`, `type={Tugas akhir sarjana terapan tidak diterbitkan}`, atau lainnya.
  - Nama penugasan akhir lainnya cukup disesuaikan seperti contoh sebelumnya.

**Contoh BibTeX**

```bibtex
@mastersthesis{dwipayana2017:parkir,
    author = {I Made Murti Wangsa Dwipayana},
    type = {Unpublished bachelor's thesis},
    year = 2017,
    title = {Analisis Karakteristik dan Kebutuhan Parkir di Kawasan Pariwisata {ITDC} {N}usa {D}ua},
    school = {Universitas Udayana}
}
```

**Contoh BibLaTeX**

```bibtex
@thesis{dwipayana2017:parkir,
    author      = {I Made Murti Wangsa Dwipayana},
    type        = {Skripsi sarjana tidak diterbitkan},
    date        = 2017,
    title       = {Analisis Karakteristik dan Kebutuhan Parkir di Kawasan Pariwisata {ITDC} {N}usa {D}ua},
    institution = {Universitas Udayana}
}
```

**Hasil**

> Dwipayana, I. M. M. W. (2017). _Analisis karakteristik dan kebutuhan parkir di kawasan pariwisata ITDC Nusa Dua_ (Unpublished bachelor’s thesis). Universitas Udayana.


### _Makalah yang Dipresentasikan_

#### Format Sesuai LaTeX/Bib (Disarankan)

Makalah yang dipresentasikan di dalam seminar/prosiding termasuk ke dalam kategori _in-proceeding_ dengan _entry_ `@inproceedings`.

**Contoh BibTeX**

```bibtex
@inproceedings{mariam-2019:saintek-kebencanaan:pangan-darurat,
    author = {Siti Mariam},
    year = 2019,
    month = oct,
    day = 3,
    title = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    booktitle = {Seminar Nasional Matematika, Sains, dan Teknologi},
    address = {Bandung}
}
```

**Contoh BibLaTeX**

_Entry_ tetap `@inproceedings`, `year`/`month`/`day` bisa digabung jadi `date` dan `address` diganti `location`.

```bibtex
@inproceedings{mariam-2019:saintek-kebencanaan:pangan-darurat,
    author    = {Siti Mariam},
    date      = {2019-10-03},
    title     = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    booktitle = {Seminar Nasional Matematika, Sains, dan Teknologi},
    location  = {Bandung}
}
```

**Hasil**

_Bahasa Inggris_

> Mariam, S. (2019, October 3). Pengembangan pangan darurat untuk memenuhi kebutuhan gizi
masyarakat di daerah terdampak bencana. In _Seminar nasional matematika, sains, dan teknologi_. Bandung.

_Bahasa Indonesia_

> Mariam, S. (2019, Oktober 3). Pengembangan pangan darurat untuk memenuhi kebutuhan gizi
masyarakat di daerah terdampak bencana. Dalam _Seminar nasional matematika, sains, dan teknologi_. Bandung.

#### Format yang Menyesuaikan Pedoman Karya Tulis Universitas Terbuka (APA) ![MKWI4560](https://img.shields.io/badge/MKWI4560-p?style=flat-square&logo=bookstack&logoColor=white&color=blue)

Format APA dalam pedoman UT agak berbeda dengan format LaTeX/Bib. Contoh yang diberikan adalah format seperti ini:

> `Nama penulis/penyaji`. (`Tanggal Tahun, Bulan Hari`). _`Judul makalah`_ [Paper presentation]. `Nama seminar`, `Alamat penyelenggaraan`.

Contoh begitu adalah format yang agak laen dalam LaTeX/Bib, yang tampak mengajarkan budaya buruk dalam penggunaan _word processor_ dan "suntikan" _reference manager_. Kemungkinan dapat terjadi saat daftar pustaka dipilih dan "disuntikkan" ke dokumen, lalu dengan sengaja menambahkan [Paper presentation] dengan diketik manual di akhir judul. Daftar pustaka yang dimunculkan oleh _reference manager_ (yang berasal dari hasil Bib dan informasi pengutipan dokumen) tidak seharusnya diubah-ubah begitu.

Cara yang disarankan agar bisa sedikit mirip adalah menggunakan _entry_ `@misc` dengan format seperti ini:

**Format Bahasa Inggris**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = ...,
    day          = ...,
    title        = {...},
    howpublished = {[Paper presentation]. NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Format Bahasa Indonesia**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = ...,
    day          = ...,
    title        = {...},
    howpublished = {[Presentasi makalah]. NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Contoh BibTeX**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = oct,
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    howpublished = {[Paper presentation]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, October 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_. [Paper presentation]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

**Contoh BibTeX (Bahasa Indonesia)**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = oct,
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    howpublished = {[Presentasi makalah]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, Oktober 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_. [Presentasi makalah]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

Hasilnya memang agak berbeda karena [Paper presentation] atau [Presentasi makalah] berada di luar judul. Jika Anda sedang menyusun karya tulis bersama pembimbing dan sedang ragu, coba beranikan untuk berdiskusi dengan pembimbing Anda. Harusnya cara ini lebih lazim digunakan, atau lebih baik gunakan _entry_ `@inproceedings` agar lebih selaras dengan fungsi Bib-nya.

<details>
<summary>Cara yang Paling Memaksa</summary>

Agar tampak mirip dengan teks [Paper presentation] yang ditulis tegak (walau sebenarnya tidak disarankan), cara penulisannya dalam Bib harus sedikit kreatif, yaitu memakai `@misc` kemudian mengetikkan `\textup{[Paper presentation]}`/`\textup{[Presentasi makalah]}` di akhir judul (`title`) seperti berikut:

**Format yang Sedikit Maksa dalam Bahasa Inggris**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = {...},
    day          = ...,
    title        = {... \textup{[Paper presentation]}},
    howpublished = {NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Format yang Sedikit Maksa dalam Bahasa Indonesia**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = {...},
    day          = ...,
    title        = {... \textup{[Presentasi makalah]}},
    howpublished = {NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Contoh BibTeX**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = oct,
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana \textup{[Paper presentation]}},
    howpublished = {Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, October 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_ [Paper presentation]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

**Contoh BibTeX (Bahasa Indonesia)**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = {Oktober},
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana \textup{[Presentasi makalah]}},
    howpublished = {Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, Oktober 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_ [Presentasi makalah]. Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

</details>

<details>
<summary>Cara Lainnya</summary>

Cara lain yang dapat dicoba meski hasilnya akan berbeda adalah dengan format seperti ini:

**Format Alternatif dalam Bahasa Inggris**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = {...},
    day          = ...,
    title        = {...},
    howpublished = {Paper presentation in NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Format Alternatif dalam Bahasa Indonesia**

```bibtex
@misc{KATA_TUNJUK,
    author       = {...},
    year         = ...,
    month        = {...},
    day          = ...,
    title        = {...},
    howpublished = {Presentasi makalah dalam NAMA_SEMINAR/PROSIDING, ALAMAT}
}
```

**Contoh BibTeX**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = oct,
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    howpublished = {Paper presentation in Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, October 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_. Paper presentation in Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

**Contoh BibTeX**

```bibtex
@misc{mariam-2019:pangan-darurat,
    author       = {Siti Mariam},
    year         = 2019,
    month        = oct,
    day          = 3,
    title        = {Pengembangan Pangan Darurat untuk Memenuhi Kebutuhan Gizi Masyarakat di Daerah Terdampak Bencana},
    howpublished = {Presentasi makalah dalam Seminar Nasional Matematika, Sains, dan Teknologi, Bandung}
}
```

**Hasil**

> Mariam, S. (2019, Oktober 3). _Pengembangan pangan darurat untuk memenuhi kebutuhan gizi masyarakat di daerah terdampak bencana_. Presentasi makalah dalam Seminar Nasional Matematika, Sains, dan Teknologi, Bandung.

</details>

### _Situs Web Online_

Situs _web online_ menggunakan _entry_ `@misc` atau bisa juga `@online` (BibLaTeX).

**Contoh BibTeX**

```bibtex
@misc{soekatno-2021:konjungsi-dimana,
    author  = {Revi Soekatno},
    year    = 2021,
    month   = may,
    day     = 11,
    title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
    urldate = {September 14, 2025},
    url     = {https://qr.ae/p2iXdi}
}
```

**Contoh BibLaTeX**

```bibtex
@online{soekatno-2021:konjungsi-dimana,
    author  = {Revi Soekatno},
    date    = {2021-05-11},
    title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
    urldate = {2025-09-14},
    url     = {https://qr.ae/p2iXdi}
}
```

**Hasil**

_Bahasa Inggris_

> Soekatno, R. (2021, May 11). _Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?_. Retrieved September 14, 2025, from https://qr.ae/p2iXdi

_Bahasa Indonesia_

> Soekatno, R. (2021, Mei 11). _Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?_. Diakses September 14, 2025, dari https://qr.ae/p2iXdi





<br><br><br><br><br>
<h1 align="center">Referensi Silang <img src="https://img.shields.io/badge/hyperref-package?style=flat-square&logo=hackthebox&logoColor=white&color=indianred" /></h1>

## Kompatibilitas Perintah Sitasi

Sebelum masuk ke perintah-perintah sitasi, ada dua hal penting soal kompatibilitas perintah sitasi di _template_ ini.

> [!IMPORTANT]
> **Perintah `natbib` dapat dipakai di BibTeX atau BibLaTeX.** 
> 
> Perintah seperti `\citet`, `\citep`, dst. dapat digunakan di BibTeX yang dikombinasikan dengan `natbib` maupun BibLaTeX (dengan opsi `natbib=true`, sudah aktif secara bawaan untuk `biblatex-apa`/`biblatex-ieee` pada _template_ ini). Perintah tersebut berbeda dari perintah _native_ `apacite` (`\citeA`, dst.) atau _native_ BibLaTeX (`\textcite`, dst.) yang masing-masing hanya berfungsi di mesinnya sendiri. Jika Anda memakai BibLaTeX, Anda bebas memilih pemakaian perintah `natbib` atau perintah _native_ BibLaTeX.
> 
> **Data pustaka BibTeX bisa diproses oleh BibLaTeX, namun tidak kebalikannya.** 
>
> BibLaTeX dapat memproses `reference.bib` yang ditulis dengan _syntax_ BibTeX lama (`year`/`month`/`day` terpisah, `@techreport`, `address`, dst.) karena field lama bisa dikenali sebagai padanan otomatis. Akan tetapi, BibTeX klasik tidak dapat memproses _syntax_ khusus BibLaTeX (`date={...}`, `@online`, `@thesis`, `journaltitle`, dst.) dan akan menghasilkan _error_.

## Perintah Pengutipan (Sitasi)

### _Perintah Sitasi Native_ `apacite`

Perintah berikut hanya tersedia bila memuat paket `apacite` (BibTeX, seperti yang dijadikan setelan bawaan untuk APA 6). **Tidak dikenal** oleh `natbib` murni maupun BibLaTeX.

| Perintah | Fungsi | Contoh Keluaran |
| --- | --- | --- |
| `\citeA{key}` | Naratif | Sucipto (2025) |
| `\cite{key}` | Dalam kurung | (Sucipto, 2025) |
| `\citeNP{key}` | Tanpa kurung sama sekali | Sucipto, 2025 |
| `\shortcite{key}` | Versi ringkas (tanpa nama, jika sudah pernah disebut) | (2025) |
| `\citeauthor{key}` | Nama penulis saja | Sucipto |
| `\citeyear{key}` | Tahun saja | 2025 |
| `\citeyearNP{key}` | Tahun saja, tanpa kurung | 2025 |
| `\fullcite{key}` | Kutipan lengkap ala catatan kaki | Sucipto, A. (2025). ... |


### _Perintah Sitasi_ `natbib`

Perintah berikut tersedia bila memuat paket `natbib`, yang dapat dipakai di BibTeX maupun BibLaTeX. _Template_ ini sudah menyertakan `natbib`. Keluarannya berubah tergantung gaya selingkung referensi yang dipilih. Dalam hal ini, APA menggunakan _author-year_, sementara IEEE menggunakan _nomorik_.

| Perintah | Fungsi | Hasil dengan _Author-Year_ | Hasil dengan Nomorik |
| --- | --- | --- | --- |
| `\citet{key}` | Naratif | Sucipto (2025) | Sucipto [1] |
| `\citep{key}` | Dalam kurung | (Sucipto, 2025) | [1] |
| `\citet*{key}` | Naratif, paksa semua penulis | Sucipto, Ahmad, & Wijaya (2025) | Sucipto, Ahmad, dan Wijaya [1] |
| `\citep*{key}` | Dalam kurung, paksa semua penulis | (Sucipto, Ahmad, & Wijaya, 2025) | [1] _(tidak berpengaruh karena sudah nomorik)_ |
| `\citeauthor{key}` | Nama saja | Sucipto | Sucipto |
| `\citeyear{key}` | Tahun saja | 2025 | 2025 _(tetap tahun meski mode `numbers` aktif)_ |
| `\citealt{key}` | Seperti `\citet`, tanpa kurung otomatis | Sucipto 2025 | Sucipto 1 |
| `\citealp{key}` | Seperti `\citep`, tanpa kurung terluar | Sucipto, 2025 | 1 |

> [!NOTE]
> `\citeyear{key}` selalu menampilkan tahun walau sedang memakai `IEEEtranN` dengan opsi `numbers`.


### _Perintah Sitasi Native BibLaTeX_

Perintah berikut hanya tersedia bila memuat paket `biblatex` (menggunakan setelan `biblatex` di _document class template_). Perintah berikut **tidak dikenal** oleh BibTeX klasik (baik `apacite` maupun `natbib`).

| Perintah | Fungsi | Contoh Keluaran |
| --- | --- | --- |
| `\textcite{key}` | Naratif | Sucipto (2025) |
| `\parencite{key}` | Dalam kurung | (Sucipto, 2025) |
| `\autocite{key}` | Otomatis menyesuaikan `style` yang aktif | _(mengikuti `style=apa6`/`style=apa`/`style=ieee`)_ |
| `\citeauthor{key}` | Nama saja | Sucipto |
| `\citeyear{key}` | Tahun saja | 2025 |
| `\footcite{key}` | Kutipan sebagai catatan kaki (_footnote_) | _(tampil di catatan kaki halaman)_ |
| `\fullcite{key}` | Kutipan lengkap | Sucipto, A. (2025). ... |


### _Padanan Perintah APA Cite, NatBib, dan BibLaTeX_

Tabel berikut adalah padanan fungsi yang setara untuk APA Cite, NatBib, dan BibLaTeX.

| Fungsi | `apacite` | `natbib` | BibLaTeX |
| --- | --- | --- | --- |
| Naratif | `\citeA{key}` | `\citet{key}` | `\textcite{key}` |
| Dalam kurung | `\cite{key}` | `\citep{key}` | `\parencite{key}` |
| Tanpa kurung | `\citeNP{key}` | `\citealt{key}`/`\citealp{key}` | — |
| Nama saja | `\citeauthor{key}` | `\citeauthor{key}` | `\citeauthor{key}` |
| Tahun saja | `\citeyear{key}` | `\citeyear{key}` | `\citeyear{key}` |
| Kutipan lengkap | `\fullcite{key}` | — | `\fullcite{key}` |

> [!NOTE]
> Karena `natbib` dapat dipakai bersama BibLaTeX, perintah pada kolom `natbib` dan kolom BibLaTeX **sama-sama berfungsi** ketika memakai `biblatex-apa`/`biblatex-ieee` di _template_ ini. Silakan pilih sesuai kenyamanan.


## Kutipan: Sitasi Naratif

Pada sitasi naratif, nama penulis maupun judul (jika tanpa penulis) ditulis berbarengan sesuai dengan alur bacaan teksnya. Untuk memunculkan sitasi naratif di APA 6 BibTeX `apacite`, gunakan perintah `\citeA{KATA_TUNJUK}` dengan `KATA_TUNJUK` yang sesuai dengan daftar pustaka. Selain `\citeA`, Anda bisa menggunakan perintah `\citet` dari NatBib.

### _Kutipan Langsung Pendek_

Kutipan pendek berisi kurang/sama dengan 40 kata. Kutipan langsung pendek diawali dengan menggunakan tanda petik buka (`` ` ``/``` `` ```/`‘`/`“`) dan diakhiri tanda petik tutup (`'`/`''`/`’`/`”`).

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan APA 6 `apacite` (BibTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \citeA{soekatno-2021:konjungsi-dimana}, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya.''
> ```
>
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \citet{soekatno-2021:konjungsi-dimana}, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya.''
> ```
>
> **Contoh dengan BibLaTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \textcite{soekatno-2021:konjungsi-dimana}, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya.''
> ```
>
> **Hasil** 
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/37af2a3d-77e5-4de3-948c-26665d914439" />
> </p>

### _Kutipan Langsung Panjang_

Kutipan panjang berisi lebih dari 40 kata. Kutipan langsung panjang ditulis menggunakan _block quotation_ dengan menggunakan _environment_ `quote`. Untuk kebutuhan estetika, _template_ ini juga sudah menyediakan _environment_ `blockquote` dan `indentbquote` dengan bantuan `tcolorbox` untuk membungkus kutipan di dalam _blockquote_ yang bergaya.

> Kutipan panjang yang menggunakan `blockquote` atau `indentbquote` akan tampil mirip seperti ini. Iya, seperti ini, yang sedang Anda lihat/baca di Markdown.

#### Contoh dengan `quote`

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. > \citet{soekatno-2021:konjungsi-dimana} melontarkan pendapatnya sebagai berikut:
> 
> \begin{quote}
>     Kata penghubung ``di mana'' itu tidak baku dan bahkan banyak yang mengecamnya. Di sisi lain, penggunaan ``di mana'' itu sangat praktis, terutama untuk menerjemahkan teks dari bahasa Eropa, seperti bahasa Inggris, Belanda, Prancis, Jerman, dan lainnya. Kalau tanya pendapat saya, jika tidak baku sebaiknya dihindari apabila menulis teks formal. Kecuali sulit untuk tidak menggunakannya.
> \end{quote}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/1130d9ed-570f-431a-99d3-c2950cb12f1a" />
> </p>

#### Contoh dengan `blockquote`

> [!IMPORTANT]
> `blockquote` adalah bagian dari `tcolorbox`. _Template_ ini sejak versi 2 tidak lagi memuat `tcolorbox` sebagai bawaan. Jika ingin menggunakannya, Anda harus memuat `tcolorbox` dulu.
> 
> <details>
> <summary>Panduan</summary>
> 
> Buka _file_ `main.tex` dan temukan keterangan ini:
> 
> ```latex
> %===========================================%
> %     Package yang Aman untuk Dimatikan     %
> %===========================================%
> ```
>
> Kemudian hilangkan _comment_ pada `\usepackage[most]{tcolorbox}`.
>
> ```latex
> % --- Text Box [On/Off] ---
> %
> %     Environment yang terpengaruh:
> %     - lstcode ------┐ lstlisting yang terintegrasi tcolorbox
> %     - lstcodecap ---┘
> %     - blockquote ---┐ Kutipan bergaris vertikal di kiri
> %     - indentbquote -┘
> %     - textbox --- Kotak teks
> %     - theorembox ---┐ Kotak teorema
> %     - lemmabox      |
> %     - definitionbox |
> %     - example ------┘
> %
> \usepackage[most]{tcolorbox}
> ```
> </details>

> [!NOTE]
> Untuk penulisan ilmiah, harap tunjukkan contoh hasil di bawah ini dan tanyakan kepada dosen pembimbing Anda apakah boleh menulis kutipan dengan cara seperti ini.

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. > \citet{soekatno-2021:konjungsi-dimana} melontarkan pendapatnya sebagai berikut:
> 
> \begin{blockquote}
>     Kata penghubung ``di mana'' itu tidak baku dan bahkan banyak yang mengecamnya. Di sisi lain, penggunaan ``di mana'' itu sangat praktis, terutama untuk menerjemahkan teks dari bahasa Eropa, seperti bahasa Inggris, Belanda, Prancis, Jerman, dan lainnya. Kalau tanya pendapat saya, jika tidak baku sebaiknya dihindari apabila menulis teks formal. Kecuali sulit untuk tidak menggunakannya.
> \end{blockquote}
> ```
> 
> **Hasil**
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/cab079ee-ed59-4ba9-af2c-1e2621ab7c54" />
> </p>

#### Contoh dengan `indentbquote`

> [!IMPORTANT]
> `indentbquote` adalah bagian dari `tcolorbox`. _Template_ ini sejak versi 2 tidak lagi memuat `tcolorbox` sebagai bawaan. Jika ingin menggunakannya, Anda harus memuat `tcolorbox` dulu.
> 
> <details>
> <summary>Panduan</summary>
> 
> Buka _file_ `main.tex` dan temukan keterangan ini:
> 
> ```latex
> %===========================================%
> %     Package yang Aman untuk Dimatikan     %
> %===========================================%
> ```
>
> Kemudian hilangkan _comment_ pada `\usepackage[most]{tcolorbox}`.
>
> ```latex
> % --- Text Box [On/Off] ---
> %
> %     Environment yang terpengaruh:
> %     - lstcode ------┐ lstlisting yang terintegrasi tcolorbox
> %     - lstcodecap ---┘
> %     - blockquote ---┐ Kutipan bergaris vertikal di kiri
> %     - indentbquote -┘
> %     - textbox --- Kotak teks
> %     - theorembox ---┐ Kotak teorema
> %     - lemmabox      |
> %     - definitionbox |
> %     - example ------┘
> %
> \usepackage[most]{tcolorbox}
> ```
> </details>

> [!NOTE]
> Untuk penulisan ilmiah, harap tunjukkan contoh hasil di bawah ini dan tanyakan kepada dosen pembimbing Anda apakah boleh menulis kutipan dengan cara seperti ini.

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. > \citet{soekatno-2021:konjungsi-dimana} melontarkan pendapatnya sebagai berikut:
> 
> \begin{indentbquote}
>     Kata penghubung ``di mana'' itu tidak baku dan bahkan banyak yang mengecamnya. Di sisi lain, penggunaan ``di mana'' itu sangat praktis, terutama untuk menerjemahkan teks dari bahasa Eropa, seperti bahasa Inggris, Belanda, Prancis, Jerman, dan lainnya. Kalau tanya pendapat saya, jika tidak baku sebaiknya dihindari apabila menulis teks formal. Kecuali sulit untuk tidak menggunakannya.
> \end{indentbquote}
> ```
> 
> **Hasil**
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/7d3de9bf-857e-4633-956c-4554ae959fe3" />
> </p>


### _Kutipan Tidak Langsung Panjang dan Pendek_

Kutipan tidak langsung biasanya ditulis mengikuti seperti paragraf yang ada, serta isinya sedikit dimodifikasi agar tidak sama persis seperti kalimat aslinya.

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan APA 6 `apacite` (BibTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \citeA{soekatno-2021:konjungsi-dimana}, kata penghubung `di mana' yang biasa mereka gunakan sebenarnya tidak baku dalam bahasa Indonesia, bahkan tidak sedikit juga yang mengecamnya.
> ```
> 
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \citet{soekatno-2021:konjungsi-dimana}, kata penghubung `di mana' yang biasa mereka gunakan sebenarnya tidak baku dalam bahasa Indonesia, bahkan tidak sedikit juga yang mengecamnya.
> ```
>
> **Contoh dengan BibLaTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Menurut \textcite{soekatno-2021:konjungsi-dimana}, kata penghubung `di mana' yang biasa mereka gunakan sebenarnya tidak baku dalam bahasa Indonesia, bahkan tidak sedikit juga yang mengecamnya.
> ```
>
> **Hasil**
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/8bb4a466-fc72-4ecc-9dbe-7e6d9f21e6e1" />
> </p>


## Kutipan: Sitasi Dalam Kurung

Pada sitasi dalam kurung, nama penulis maupun judul (jika tanpa penulis) ditulis di akhir kutipan. Untuk memunculkan sitasi dalam kurung, gunakan perintah `\cite{KATA_TUNJUK}` dengan `KATA_TUNJUK` yang sesuai dengan daftar pustaka. Selain `\cite`, Anda juga bisa memakai `\citep` dari NatBib.

### _Kutipan Langsung Pendek_

Kutipan pendek berisi kurang/sama dengan 40 kata. Kutipan langsung pendek diawali dengan menggunakan tanda petik buka (`` ` ``/``` `` ```/`‘`/`“`) dan diakhiri tanda petik tutup (`'`/`''`/`’`/`”`).

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan BibTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Salah satu pecinta wikipedia dan bahasa Indonesia berpendapat, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya'' \cite{soekatno-2021:konjungsi-dimana}.
> ```
>
> **Contoh dengan NatBib (BibTeX atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Salah satu pecinta wikipedia dan bahasa Indonesia berpendapat, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya'' \citep{soekatno-2021:konjungsi-dimana}.
> ```
> 
> **Contoh dengan BibLaTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Salah satu pecinta wikipedia dan bahasa Indonesia berpendapat, ``Kata penghubung `di mana' itu tidak baku dan bahkan banyak yang mengecamnya'' \parencite{soekatno-2021:konjungsi-dimana}.
> ```
>
> **Hasil**
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/45d6d7ce-f194-4722-b0b7-ca2a80bc0c54" />
> </p>


### _Kutipan Tidak Langsung Pendek dan Panjang_

Kutipan tidak langsung biasanya ditulis mengikuti seperti paragraf yang ada, serta isinya sedikit dimodifikasi agar tidak sama persis seperti kalimat aslinya.

> **Contoh dalam `reference.bib`**
> 
> ```bibtex
> @online{soekatno-2021:konjungsi-dimana,
>     author  = {Revi Soekatno},
>     year    = {2021},
>     month   = {Mei},
>     day     = 11,
>     title   = {Bagaimana penggunaan kata penghubung ``di mana''? Apakah ini baku?},
>     urldate = {September 14, 2025},
>     url     = {https://qr.ae/p2iXdi}
> }
> ```
> 
> **Contoh dengan BibTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Kata penghubung `di mana' sebenarnya tidak baku dalam bahasa Indonesia, bahkan ada beberapa kalangan yang mengecamnya \cite{soekatno-2021:konjungsi-dimana}.
> ```
>
> **Contoh dengan NatBib (BibTex atau BibLaTeX)**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Kata penghubung `di mana' sebenarnya tidak baku dalam bahasa Indonesia, bahkan ada beberapa kalangan yang mengecamnya \citep{soekatno-2021:konjungsi-dimana}.
> ```
>
> **Contoh dengan BibLaTeX**
> 
> ```tex
> Kebiasaan menggunakan ``di mana'' selayaknya \textit{``where''} sebagai kata sambung turut membawa rasa prihatin bagi beberapa kalangan. Kata penghubung `di mana' sebenarnya tidak baku dalam bahasa Indonesia, bahkan ada beberapa kalangan yang mengecamnya \parencite{soekatno-2021:konjungsi-dimana}.
> ```
> 
> **Hasil**
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/0da1c9ce-ea51-4725-aa37-af3a628f2cbe" />
> </p>





## _Heading_

_Heading_ dapat ditunjuk dengan mudah menggunakan referensi silang otomatis. Anda dapat menunjuk _heading_ tertentu seperti "Bagian 3", "Sub-bagian 3.4", "Sub-sub-bagian 3.4.2", dengan nomor yang bisa berubah-ubah secara otomatis saat direvisi. Penunjukan tersebut juga bisa dikombinasikan dengan kalimat seperti "lihat Bagian 3", "dalam Sub-bagian 3.4", dan lainnya sesuai kebutuhan.

Syarat utamanya adalah harus ada perintah `\label{KATA_TUNJUK}` (`KATA_TUNJUK` diisi dengan nama yang Anda inginkan) di bagian _heading_ yang ingin dirujuk, misalnya seperti ini.

```tex
\chapter{Pembahasan} \label{pembahasan}

...

\section{Kebudayaan Bahasa} \label{kebudayaan-bahasa}

...

\subsection{Terbiasanya Menggunakan ``di Mana'' sebagai Konjungsi} \label{terbiasanya-dimana-konjungsi}

...
```

Kemudian Anda dapat menunjuknya dengan menggunakan: 

- perintah `\autoref{KATA_TUNJUK}` untuk memunculkan bagian dan nomornya, seperti `Bagian 3.1`
- perintah `\ref{KATA_TUNJUK}` untuk memunculkan nomornya saja, seperti `3.1`


## Gambar

Gambar dapat ditunjuk dengan mudah menggunakan referensi silang otomatis. Anda dapat menunjuk gambar tertentu seperti "Gambar 4" dengan nomor yang bisa berubah-ubah secara otomatis saat direvisi. Penunjukan tersebut juga bisa dikombinasikan dengan kalimat seperti "lihat Gambar 4", "Gambar 4 menunjukkan", dan lainnya sesuai kebutuhan.

Syarat utamanya adalah harus ada perintah `\label{KATA_TUNJUK}` (`KATA_TUNJUK` diisi dengan nama yang Anda inginkan) di dalam _environment_ `figure`, misalnya seperti ini.

```tex
\begin{figure}[H]
    ...
    \label{fig:rel-kereta}
    ...
\end{figure}
```

Kemudian gambar tersebut dapat dirujuk dengan menggunakan:

- perintah `\autoref{KATA_TUNJUK}` untuk memunculkan "Gambar" dan nomor, seperti `Gambar 4`
- perintah `\ref{KATA_TUNJUK}` untuk memunculkan nomor gambarnya saja, seperti `4`


## Tabel

Tabel dapat ditunjuk dengan mudah menggunakan referensi silang otomatis. Anda dapat menunjuk tabel tertentu seperti "Tabel 4" dengan nomor yang bisa berubah-ubah secara otomatis saat direvisi. Penunjukan tersebut juga bisa dikombinasikan dengan kalimat seperti "lihat Tabel 4", "Tabel 4 menunjukkan", "data dalam Tabel 4", dan lainnya sesuai kebutuhan.

Syarat utamanya adalah harus ada perintah `\label{KATA_TUNJUK}` (`KATA_TUNJUK` diisi dengan nama yang Anda inginkan) di dalam _environment_ `table`, misalnya seperti ini.

```tex
\begin{table}[H]
    ...
    \label{table:BPS-jemaah-haji}
    ...
\end{table}
```

Atau dalam `tabularray` yang lebih mandiri harus ada `label={KATA_TUNJUK}`, misalnya seperti ini.

```tex
\begin{talltblr}[..., label={BPS-jemaah-haji},...]{
    ...
}
    ...
\end{talltblr}
```

```tex
\begin{longtblr}[..., label={table:BPS-jemaah-haji},...]{
    ...
}
    ...
\end{longtblr}
```

Kemudian tabel tersebut dapat dirujuk dengan menggunakan:

- perintah `\autoref{KATA_TUNJUK}` untuk memunculkan "Tabel" dan nomor, seperti `Tabel 4`
- perintah `\ref{KATA_TUNJUK}` untuk memunculkan nomor tabelnya saja, seperti `4`


## Kode Program

Kode program `lstlisting` dapat ditunjuk dengan mudah menggunakan referensi silang otomatis. Anda dapat menunjuk kode tertentu seperti "Kode 4" dengan nomor yang bisa berubah-ubah secara otomatis saat direvisi. Penunjukan tersebut juga bisa dikombinasikan dengan kalimat seperti "lihat Kode 4", "Kode 4 menunjukkan", "algoritma yang digunakan pada Kode 4 adalah" dan lainnya sesuai kebutuhan.

Syarat utamanya adalah harus ada bagian `label={KATA_TUNJUK}` (`KATA_TUNJUK` diisi dengan nama yang Anda inginkan) pada setelan `lstlisting`, misalnya seperti ini.

```tex
\begin{lstlisting}{..., label={code:log-journalctl}, ...}
...
\end{lstlisting}
```

Kemudian kode tersebut dapat dirujuk dengan menggunakan:

- perintah `\autoref{KATA_TUNJUK}` untuk memunculkan "Kode" dan nomor, seperti `Kode 4`
- perintah `\ref{KATA_TUNJUK}` untuk memunculkan nomor kodenya saja, seperti `4`


## Matematika

Teks atau rumus matematika dapat ditunjuk dengan mudah menggunakan referensi silang otomatis. Anda dapat menunjuk bagian tertentu seperti "Persamaan 1" atau "(1)" dengan nomor yang bisa berubah-ubah secara otomatis saat direvisi. Penunjukan tersebut juga bisa dikombinasikan dengan kalimat seperti "lihat (1)", "Persamaan 1 menunjukkan", "rumus yang digunakan untuk menyelesaikan bagian (1) adalah" dan lainnya sesuai kebutuhan.

Syarat utamanya adalah harus ada perintah `\label{KATA_TUNJUK}` (`KATA_TUNJUK` diisi dengan nama yang Anda inginkan) pada bagian matematika, misalnya seperti ini.

```tex
\begin{equation}
    ... \label{eq:rumus-derivatif}
\end{equation}
```

Untuk tulisan matematika yang lebih dari sebaris, Anda bisa menggunakan `\nonumber` untuk menghilangkan nomor pada bagian yang tidak ingin diberi nomor, misalnya seperti ini.

```tex
\begin{align}
    ... \label{eq:rumus-awal} \\
    ... \nonumber \\
    ...
\end{align}
```

Kemudian bagian tersebut dapat dirujuk dengan menggunakan:

- perintah `\autoref{KATA_TUNJUK}` untuk memunculkan "Persamaan" dan nomor, seperti `Persamaan 1`
- perintah `\eqref{KATA_TUNJUK}` untuk memunculkan nomornya saja dalam kurung, seperti `(1)`
- perintah `\ref{KATA_TUNJUK}` untuk memunculkan nomornya saja, seperti `1`

> [!IMPORTANT]
> Ada aturan dalam karya tulis ilmiah saat ingin merujuk/referensi silang matematika.
> 
> - Selalu rujuk dengan nomor dalam kurung seperti `(1)`, `(2)`, dan seterusnya
> - Jangan gunakan kata seperti `Persamaan 1`, `persamaan 1`, `pers. 1`, atau `Pers. 1`
> - Jika dirujuk di awal kalimat, gunakan kata seperti `Persamaan 1`, `Persamaan 2`, dan seterusnya
>
> Untuk memenuhi aturan di atas, silakan gunakan:
> 
> - Perintah `\eqref{...}` dalam kalimat untuk memunculkan `(1)`, `(2)`, `(3)`, ..., `(x)`
> - Perintah `\autoref{...}` hanya di awal kalimat untuk memunculkan `Persamaan 1`, `Persamaan 2`, `Persamaan 3`, ..., `Persamaan x`