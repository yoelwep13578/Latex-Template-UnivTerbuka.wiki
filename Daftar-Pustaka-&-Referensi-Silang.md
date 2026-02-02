# Mengenal BibTeX

BibTeX adalah sebuah sistem manajemen referensi yang memisahkan data sumber sitasi (disimpan dalam _file_ `.bib`) dengan tampilan sitasi yang ada di dalam dokumen. Keuntungannya adalah Anda cukup memasukkan data sekali (di dalam `reference.bib`), dan Anda bisa mengutipnya berkali-kali dengan format yang sama.

## Format Dasar

```bibtex
@ENTRY{KATA_TUNJUK,
    FIELD={ISIAN_FIELD},
    ...
}
```

- `ENTRY` adalah jenis pustaka yang akan ditambahkan. Dapat diisi seperti `@article`, `@book`, `@online`, `@misc`, dll.
- `KATA_TUNJUK` adalah _citekey_/kata tunjuk yang akan digunakan untuk memanggil rujukan dari pustaka ini. Dapat diisi dengan bebas, namun biasanya berformat seperti `namabelakang2026:julukantulisan` atau bisa juga `namabelakang-2026:julukantulisan`.
- `FIELD` umumnya diisi dengan `author`, `year`, `title`, dll.
- `ISIAN_FIELD` diisi sesuai _field_ yang berkenaan.

## Contoh Isian _Field_

Sebagian besar _field_ dapat diisi dengan teks biasa. Contoh yang dibahas di bawah ini hanyalah _field_ yang dapat mengubah tampilan teks, seperti penukaran posisi nama lengkap atau standar APA otomatis yang membuat judulnya menjadi _sentence case_.

### _Author_

Nama lengkap penulis dalam APA biasanya diawali dengan nama belakang, lalu singkatan dari bagian nama depan ke bagian nama belakang.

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

### _Title_

Judul dalam APA biasanya akan tampil dengan _sentence case_ (huruf kapital hanya di awal kalimat).

```bibtex
title={Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka}
```

> Sosialisasi penulisan latex bagi mahasiswa universitas terbuka

Untuk menjaga bagian teks agar tetap seperti teks asli, bungkuslah dengan `{}`.

```bibtex
title={Sosialisasi Penulisan Dokumen {LaTeX} bagi Mahasiswa {U}niversitas {T}erbuka}
````

> Sosialisasi penulisan dokumen LaTeX bagi mahasiswa Universitas Terbuka

Untuk memaksa agar judulnya sama seperti teks asli, gunakan `{}` dua kali menjadi `{{}}`.

```bibtex
title={{Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka}}
```

> Sosialisasi Penulisan Dokumen LaTeX bagi Mahasiswa Universitas Terbuka


# Mengelola Daftar Pustaka dengan BibTeX

## Memperoleh Kode dari _Reference Manager_

Cara yang cukup mudah adalah menggunakan aplikasi seperti Zotero, Mendeley, atau EndNote. Pada dasarnya, semua aplikasi tersebut dapat menyediakan BibTeX untuk sumber yang Anda tambahkan.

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

Hampir semua penyedia jurnal (seperti Google Scholar, IEEE, ScienceDirect, ZoteroBib, doi2bib, Bibsonomy, BibTeX Search, Amazon, Nelson Beebe's collection, Citebay, SemanticScholar, ottobib, atau lainnya) menyediakan tombol "Cite" yang berisi salinan sitasi dengan berbagai _style_ dan juga BibTeX. Carilah opsi BibTeX untuk mendapatkan kode yang siap pakai, kemudian _paste_ ke dalam _file_ `reference.bib`.


## Menulis Secara Manual

Ada kalanya Anda perlu sedikit memahami penulisan kode BibTeX secara manual, baik untuk menulisnya sendiri maupun untuk memperbaiki isian yang tidak lengkap dari sumber kodenya.



### Artikel Ilmiah (dalam Jurnal)

#### Field yang Tersedia

| _Field_     | Kewajiban   | Keterangan                                               |
| ----------- | ----------- | -------------------------------------------------------- |
| `author`    | Wajib Ada   | Orang/pihak yang menulis artikel                         |
| `title`     | Wajib Ada   | Nama/judul artikel.                                      |
| `journal`   | Wajib Ada   | Nama jurnal.                                             |
| `year`      | Wajib Ada   | Tahun terbit.                                            |
| `volume`    | Opsional    | Volume/seri/jilid.                                       |
| `number`    | Opsional    | Nomor setelah keterangan volume/seri/jilid.              |
| `pages`     | Opsional    | Nomor halaman/rentang halaman.                           |
| `month`     | Opsional    | Bulan terbit.                                            |
| `day`       | Opsional    | Hari terbit.                                             |
| `note`      | Opsional    | Informasi tambahan.                                      |
| `doi`       | Non-standar | Digital Object Identifier (DOI).                         |
| `issn`      | Non-standar | International Standard Serial Number (ISSN).             |
| `zblnumber` | Non-standar | Nomor Zentralblatt Math Database.                        |
| `eprint`    | Non-standar | Informasi spesifik mengenai terbitan/cetakan elektronik. |


#### Format yang Menyesuaikan Pedoman Karya Tulis Universitas Terbuka



### Situs Berita _Online_

### Situs Web _Online_

### Disertasi Doktor

### Tesis Magister

### Skripsi, Makalah, atau Tugas Akhir Sarjana



# Referensi Silang ![hyperref](https://img.shields.io/badge/hyperref-package?style=flat-square&logo=hackthebox&logoColor=white&color=indianred)

## Kutipan: Sitasi Naratif

## Kutipan: Sitasi Dalam Kurung

## _Heading_

## Gambar

## Tabel

## Kode Program

## Matematika