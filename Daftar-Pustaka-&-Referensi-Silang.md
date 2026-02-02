# Mengenal BibTeX

BibTeX adalah sebuah sistem manajemen referensi yang memisahkan data sumber sitasi (disimpan dalam _file_ `.bib`) dengan tampilan sitasi yang ada di dalam dokumen. Keuntungannya adalah Anda cukup memasukkan data sekali (di dalam `reference.bib`), dan Anda bisa mengutipnya berkali-kali dengan format yang sama.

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

### _Month_

Bulan terbitnya tulisan dapat ditulis dengan kode 3 huruf seperti jan, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec. Nama bulan tersebut akan tampil dalam bahasa Inggris.

```bibtex
month=feb
```

> February

Cara lainnya, buat `{}` lalu isikan dengan nama bulan sesuai bahasa yang Anda gunakan.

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

### _Title_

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

> [!NOTE]
> Harap periksa lagi kode yang Anda peroleh dari penyedia sumber referensinya. Beberapa di antaranya mungkin tidak memiliki kode BibTeX yang seharusnya, entah itu salah _entry_, kurang lengkap, maupun isian _field_-nya yang tidak beres.


## Menulis Secara Manual

Ada kalanya Anda perlu sedikit memahami penulisan kode BibTeX secara manual, baik untuk menulisnya sendiri maupun untuk memperbaiki isian yang tidak lengkap dari sumber kodenya.

### Buku

Buku menggunakan _entry_ `@book`. Anda dapat menggunakan `@book` untuk setiap karya terbitan lengkap yang memiliki penerbit jelas. Dalam kebanyakan kasus, cukup isikan saja _field_ `author`, `title`, `year`, `publisher`, dan `address` agar BibTeX dapat menghasilkan kutipan yang benar.

#### Format Sesuai LaTeX/BibTeX: _Field_ yang Tersedia

| Field       | Kewajiban   | Keterangan                                   |
| ----------- | ----------- | -------------------------------------------- |
| `author`    | Wajib Ada   | Orang/pihak yang menulis buku.               |
| `editor`    | Wajib Ada   | Orang/pihak yang menyunting (edit) buku.     |
| `title`     | Wajib Ada   | Nama/judul buku.                             |
| `publisher` | Wajib Ada   | Penerbit buku.                               |
| `year`      | Wajib Ada   | Tahun terbit.                                |
| `volume`    | Opsional    | Volume/seri/jilid.                           |
| `number`    | Opsional    | Nomor setelah keterangan volume/seri/jilid.  |
| `pages`     | Opsional    | Nomor halaman/rentang halaman.               |
| `month`     | Opsional    | Bulan terbit.                                |
| `day`       | Opsional    | Hari (tanggal) terbit.                       |
| `note`      | Opsional    | Informasi tambahan.                          |
| `doi`       | Non-standar | Digital Object Identifier (DOI).             |
| `issn`      | Non-standar | International Standard Serial Number (ISSN). |
| `isbn`      | Non-standar | International Standard Book Number (ISBN).   |
| `urldate`   | Non-standar | Tanggal akses.                               |
| `url`       | Non-standar | Link URL.                                    |

**Contoh:**

```bibtex
@book{yunus-2022:panduan-matkul-karil,
    author={Mohamad Yunus and Kartono and Tuti Purwaningsih and Siti Aisyah and Dewi Juliah Ratnaningsih and Pepi Rospina and Inggit Winarni and Nang Budianto},
    year={2022},
    title={Panduan Mata Kuliah Karya Ilmiah Program Sarjana dan Diploma {IV} {U}niversitas {T}erbuka},
    address={Tangerang Selatan},
    publisher={Universitas Terbuka}
}
```

> Yunus, M., Kartono, Purwaningsih, T., Aisyah, S., Ratnaningsih, D. J., Rospina, P., … Budianto, N. (2022). _Panduan mata kuliah karya ilmiah program sarjana dan diploma IV Universitas Terbuka_. Tangerang Selatan: Universitas Terbuka.

#### Format yang Menyesuaikan Pedoman Karya Tulis Universitas Terbuka ![MKWI4560](https://img.shields.io/badge/MKWI4560-p?style=flat-square&logo=bookstack&logoColor=white&color=blue)

Format pedoman UT tidak bertentangan dengan format LaTeX/BibTeX di atas. Anda dapat menggunakannya sesuai dengan inforamsi yang perlu diisi saja, misalnya `author`, `year`, `title`, `edition`, `address`, dan `publisher`.


### Artikel Ilmiah (dalam Jurnal)

Artikel ilmiah yang telah terbit di dalam jurnal menggunakan _entry_ `@article`.

#### Format Sesuai LaTeX/BibTeX: _Field_ yang Tersedia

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
| `urldate`   | Non-standar | Tanggal akses.                                           |
| `url`       | Non-standar | Link URL.                                                |
  
**Contoh:**

```bibtex
@article{fitriani-2024:pelatihan-latex,
    author = {Fitriani and Ahmad Faisol and Aang Nuryaman and Dian Kurniasari and Bernadhita Herindri Samodera Utami},
    year = 2024,
    title = {Pelatihan {LaTeX} Menggunakan {O}verleaf untuk Meningkatkan Kemampuan Penulisan Karya Ilmiah bagi Dosen di {P}ringsewu},
    journal = {Jurnal Pengabdian Kepada Masyarakat TABIKPUN},
    volume = 5,
    number = 3,
    pages = {251--258},
    doi = {10.23960/jpkmt.v5i3.184}
}
```

> Fitriani, Faisol, A., Nuryaman, A., Kurniasari, D., & Utami, B. H. S. (2024). Pelatihan LaTeX menggunakan Overleaf untuk meningkatkan kemampuan penulisan karya ilmiah bagi dosen di Pringsewu. _Jurnal Pengabdian Kepada Masyarakat TABIKPUN, 5_(3), 251–258. doi: 10.23960/jpkmt.v5i3.184

#### Format yang Menyesuaikan Pedoman Karya Tulis Universitas Terbuka ![MKWI4560](https://img.shields.io/badge/MKWI4560-p?style=flat-square&logo=bookstack&logoColor=white&color=blue)

Format pedoman UT tidak bertentangan dengan format LaTeX/BibTeX di atas. Anda dapat menggunakannya sesuai dengan inforamsi yang prtlu saja, misalnya `author`, `year`, `title`, `journal`, `volume`, `number`, `pages`, dan `doi`.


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