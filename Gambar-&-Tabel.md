# Menyisipkan Gambar ![graphicx](https://img.shields.io/badge/graphicx-package?style=flat-square&logo=hackthebox&logoColor=white&color=forestgreen)

Dalam _template_ ini, semua gambar diletakkan di dalam _folder_ `images`. Selain format gambar umum seperti `.jpg`, `.png`, atau lainnya, Anda juga dapat menyisipkan gambar berformat `.pdf` yang berasal dari hasil kompilasi LaTeX maupun _software_ pengolahan grafik data. Perintah yang digunakan untuk menyisipkan gambar adalah `\includegraphics`.

> **Perintah yang Mendasari Penyisipan Gambar**
> ```tex
> \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> ```
> 
> - Parameter `width` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` supaya gambar memiliki lebar 70% dari lebar baris teks.
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.


## Sebaris dengan Teks (_Inline_)

<p align="center">

</p>

## Di Tengah Tanpa Keterangan

## Di Tengah dengan Keterangan

## Di Tengah dengan Keterangan dan Sumber



# Membuat Tabel

## Tabel Konvensional `tabular`

### Sebaris dengan Teks (_Inline_)

### Di Tengah Tanpa Keterangan

### Di Tengah dengan Keterangan

### Di Tengah dengan Keterangan dan Sumber

## Tabel Tabularray

### Tabel Semi-Konvensional `tblr`

#### Sebaris dengan Teks (_Inline_)

#### Di Tengah Tanpa Keterangan

#### Di Tengah dengan Keterangan

#### Di Tengah dengan Keterangan dan Sumber

### Tabel Standar `talltblr`

#### Di Tengah dengan Keterangan

#### Di Tengah dengan Keterangan dan Sumber

### Tabel Panjang `longtblr`

#### Dengan Keterangan

#### Dengan Keterangan dan Sumber