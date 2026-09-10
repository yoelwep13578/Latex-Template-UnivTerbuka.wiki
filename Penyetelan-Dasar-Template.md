> [!IMPORTANT]
> Penyederhanaan setelan ini hanya ada untuk _template_ versi 2.

<h1 align="center">Pengantar</h1>
<img src="https://github.com/user-attachments/assets/e7cc08a5-a2f3-49ec-9605-80e0aa970bba" />

Beberapa setelan dasar dapat diubah melalui _documentclass_ yang ditulis seperti ini:

```latex
\documentclass[...]{artikelmakalah}
```

Bagian `artikelmakalah` adalah _document class_ yang digunakan _template_ ini. Hal yang perlu Anda atur hanyalah mengisi pada bagian `...`.

Terdapat dua jenis penulisan opsi, di antaranya:

- Multi-pilihan, dengan menggunakan format `NAMAOPSI=NILAI`. Contohnya `heading=alpha` yang bisa berisi nilai lain seperti `heading=multi` dan seterusnya.

- _Boolean_ (on/off), dengan hanya menyebutkan `NAMAOPSI`. Contohnya dengan menulis `seccaps`, _heading level_ pertama menjadi KAPITAL SEMUA. Jika tidak ada `seccaps`, _heading level_ pertama kembali seperti semula.

**Ilustrasi Setelan _Keyval Options_**

```latex
\documentclass[heading=alpha, seccaps, seccompact]{artikelmakalah}
```

Penyetelan ini tidak harus berurutan. Anda dapat menulisnya dengan urutan senyaman Anda sendiri.

```latex
\documentclass[heading=alpha, seccompact, seccaps]{artikelmakalah}
```
```latex
\documentclass[seccaps, heading=alpha, seccompact]{artikelmakalah}
```
```latex
\documentclass[seccaps, seccompact, heading=alpha]{artikelmakalah}
```

Hasilnya akan sama saja.



<h1 align="center">Penyetelan Struktur Tulisan</h1>



## Model _Template_ Soal & Jawaban --- `soaljawab`

Pengaturan ini digunakan untuk membuat _heading level_ 1 menjadi tidak bernomor dan rata tengah. Sengaja dibuat begitu karena dalam lembar jawaban atau buku tugas, _heading level_ 1 hanya dipakai untuk bagian **"Soal"** dan **"Jawaban"** yang tidak membutuhkan penomoran.

> [!NOTE]
> Jika Anda memiliki rasa penasaran untuk menggunakan `soaljawab` pada _template_ Makalah, Skripsi, atau Artikel, lebih bagus Anda mengubur rasa penasaran itu dan jangan melakukannya.



## Jenis Penomoran _Heading_ --- `heading`

Semua jenis _template_ menggunakan penomoran _heading Alphanumeric_ `alpha`. Setelan yang digunakan saat `heading` tidak disetel atau dikosongkan dari _documentclass_ adalah _Alphanumeric_ biasa (`alpha`).

### _Alphanumeric_

Penomoran kombinasi huruf, Romawi, dan angka Arab yang paling biasa digunakan dalam karya tulisan di Indonesia. _Template_ ini juga memilih penomoran _heading alphanumeric_ sebagai bawaan.

Ada versi biasa dan _Magazine_. Versi _Magazine_ (`mag`) akan menggunakan ukuran huruf paling besar pada tingkat _heading_ pertama (Bab di makalah dan Seksi/Bagian di artikel).

<details>
<summary><b><i>Alphanumeric</i> Biasa (<code>alpha</code>)</b></summary>

**Cara Pakai**

```latex
heading=alpha
```

**Contoh Penyetelan**

```latex
\documentclass[heading=alpha, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Alphanumeric" src="https://github.com/user-attachments/assets/a5c2d16d-c147-47eb-9f13-18ee6c8eba4a" />
</p>

</details>

<details>
<summary><b><i>Alphanumeric Magazine</i> (<code>alpha-mag</code>)</b></summary>

**Cara Pakai**

```latex
heading=alpha-mag
```

**Contoh Penyetelan**

```latex
\documentclass[heading=alpha-mag, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Alphanumeric Magazine" src="https://github.com/user-attachments/assets/113baa79-a9be-4aeb-9666-32892dc3d593" />
</p>

</details>

### _Multilevel_

Penomoran terperinci yang umum digunakan pada dokumen besar. Nomornya dapat "berekor" sesuai posisi strukturnya.

Terdapat versi biasa dan _Magazine_. Versi _Magazine_ (`mag`) akan menggunakan ukuran huruf paling besar pada tingkat _heading_ pertama (Bab di makalah dan Seksi/Bagian di artikel).

<details>
<summary><b><i>Multilevel</i> Biasa (<code>multi</code>)</b></summary>

**Cara Pakai**

```latex
heading=multi
```

**Contoh Penyetelan**

```latex
\documentclass[heading=multi, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Multilevel" src="https://github.com/user-attachments/assets/4dcf27c3-b2d6-4b42-8bb2-a2c613bf1db3" />
</p>

</details>

<details>
<summary><b><i>Multilevel Magazine</i> (<code>multi-mag</code>)</b></summary>

**Cara Pakai**

```latex
heading=multi-mag
```

**Contoh Penyetelan**

```latex
\documentclass[heading=multi-mag, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Multilevel Magazine" src="https://github.com/user-attachments/assets/f7ebf5c7-c03f-4c61-972a-b2fb0dd2a4ef" />
</p>

</details>

### _APA-Like_

_Heading_ tanpa nomor seperti APA 7. _Heading level_ 1 menggunakan teks rata tengah, _level_ 2-3 menggunakan teks rata kiri, serta _level_ 4-5 menggunakan teks paragraf.

> [!NOTE]
> APA 7 hanya sampai 5 _level_ saja. Jika digunakan dalam _template_ berbasis makalah, pastikan Anda hanya menulis sampai _level_ `paragraph` saja.

**Cara Pakai**

```latex
heading=apalike
```

**Contoh Penyetelan**

```latex
\documentclass[heading=apalike, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="APA Like" src="https://github.com/user-attachments/assets/c944703f-fb20-41cb-992a-c2a6717d0dc4" />
</p>



## KAPITALISASI _HEADING_ TINGKAT PERTAMA --- `seccaps`

Ketika `seccaps` digunakan, semua huruf pada _heading level_ pertama akan menggunakan huruf kapital semua.

Hal ini sangat lumrah digunakan pada Makalah karena Bab selalu ditulis dalam huruf KAPITAL SEMUA, seperti "BAB I PENDAHULUAN".

> [!TIP]
> Guna menjaga estetika karya tulis Artikel, sebaiknya `seccaps` jangan digunakan untuk _template_ Artikel, kecuali jika Anda benar-benar dipaksa untuk menggunakannya.

<details>
<summary><b>Tanpa <code>seccaps</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Section Caps Disabled" src="https://github.com/user-attachments/assets/e510e06e-71f1-4396-be7f-75238608b2dc" />
</p>

</details>

<details>
<summary><b>Dengan <code>seccaps</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[seccaps, mainfont=times]{artikelmakalah}
```

<p align="center">
<img alt="Section Caps Enabled" src="https://github.com/user-attachments/assets/4b7ff196-ed66-48bf-9a01-3d80ee34f8db" />
</p>

</details>



## _Heading_ yang Lebih Kecil --- `seccompact`

Ukuran huruf maksimal _heading_ akan dibatasi menjadi hanya sekitar 14 pt. `seccompact` cocok digunakan untuk dokumen pendek (seperti Makalah atau Artikel sederhana) agar tetap hemat ruang, proporsional, dan sedikit lebih luas.

> [!IMPORTANT]
> `seccompact` tidak bisa digunakan untuk jenis penomoran _heading_ versi _Magazine_ `alpha-mag` atau `multi-mag`.

<details>
<summary><b>Tanpa <code>seccompact</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=times, seccaps]{artikelmakalah}
```

<p align="center">
<img alt="Section Compact Disabled" src="https://github.com/user-attachments/assets/165958ad-6aa4-4de8-beb5-8fd4ec0f1da3" />
</p>

</details>

<details>
<summary><b>Dengan <code>seccompact</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[seccompact, mainfont=times, seccaps]{artikelmakalah}
```

<p align="center">
<img alt="Section Compact Enabled" src="https://github.com/user-attachments/assets/1cb5caaf-ffc6-468d-a326-e067662550b2" />
</p>

</details>



## Struktur dengan Huruf _Sans Serif_ --- `sansstructure`

Judul _heading_, keterangan (pada gambar, tabel, dan kode), dan catatan tambahan tabel akan menggunakan huruf _sans serif_. Anda dapat menggunakan `sansstructure` supaya bagian yang sudah disebut tadi tidak bercampur dengan narasi.

> [!TIP]
> Huruf _sans serif_ yang ditunjukkan ini adalah Latin Modern Sans. Anda dapat menggantinya sesuai selera dengan membaca panduan bagian [Pilihan Huruf _Sans Serif_](#pilihan-huruf-sans-serif-----sansfont).

<details>
<summary><b>Tanpa <code>sansstructure</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=times, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada sansstructure
```

<p align="center">
<img alt="Sans Structure Disabled" src="https://github.com/user-attachments/assets/82a0c124-f3dc-4eac-9e12-f53ea497accb" />
</p>

</details>

<details>
<summary><b>Dengan <code>sansstructure</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[sansstructure, mainfont=times, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~^
```

<p align="center">
<img alt="Sans Structure Enabled" src="https://github.com/user-attachments/assets/eeb5ffcd-8314-4b1e-ac1e-2e9abd32daa8" />
</p>

</details>



## Label Daftar Sisipan --- `showlabelname`

Daftar Gambar, Tabel, dan Kode dalam bawaan LaTeX hanya menggunakan nomor sisipannya saja.

```
1.1   Skema Fenomena Dilemma Zone di Persimpangan Jalan . . . . . . . . .  4
1.2   Kerangka Teori Planned Behavior (TPB) dalam Perilaku Berkendara . .  7

2.1   Proses Kognitif Pengambilan Keputusan Manusia Menurut Teori 
      Berpikir Sistem 1 dan Sistem 2  . . . . . . . . . . . . . . . . . . 10
2.2   Kerangka Berpikir Analisis Psikologi Pengendara Sepeda Motor  . . . 17

3.1   Denah Lokasi Pengamatan Persimpangan Jalan Jebol Raya . . . . . . . 26
3.2   Tata Letak Kamera Tersembunyi (Hidden Camera) untuk Perekaman
      Perilaku  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 31
3.3   Diagram Alur (Flowchart) Tahapan Penelitian . . . . . . . . . . . . 33

4.1   Komposisi Demografi Responden Berdasarkan Usia dan Pengalaman 
      Berkendara  . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40
4.2   Ekspresi Mikro dan Gestur Tubuh Pengendara Saat Lampu Berubah Merah 44
4.3   Grafik Tingkat Kecemasan (Anxiety) Pengendara Berdasarkan Durasi 
      Lampu Merah . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47

5.1   Prototipe Desain Rekayasa Lampu Lalu Lintas dengan Penghitung Waktu 
      Mundur  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52
```

`showlabelname` dapat digunakan untuk memunculkan label "Gambar", "Tabel", "Kode", dan "Lampiran" (jika memakai Daftar Lampiran) dari daftarnya masing-masing.

```
Gambar 1.1   Skema Fenomena Dilemma Zone di Persimpangan Jalan . . . . . . . . .  4
Gambar 1.2   Kerangka Teori Planned Behavior (TPB) dalam Perilaku Berkendara . .  7

Gambar 2.1   Proses Kognitif Pengambilan Keputusan Manusia Menurut Teori 
             Berpikir Sistem 1 dan Sistem 2  . . . . . . . . . . . . . . . . . . 10
Gambar 2.2   Kerangka Berpikir Analisis Psikologi Pengendara Sepeda Motor  . . . 17

Gambar 3.1   Denah Lokasi Pengamatan Persimpangan Jalan Jebol Raya . . . . . . . 26
Gambar 3.2   Tata Letak Kamera Tersembunyi (Hidden Camera) untuk Perekaman
             Perilaku  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 31
Gambar 3.3   Diagram Alur (Flowchart) Tahapan Penelitian . . . . . . . . . . . . 33

Gambar 4.1   Komposisi Demografi Responden Berdasarkan Usia dan Pengalaman 
             Berkendara  . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40
Gambar 4.2   Ekspresi Mikro dan Gestur Tubuh Pengendara Saat Lampu Berubah Merah 44
Gambar 4.3   Grafik Tingkat Kecemasan (Anxiety) Pengendara Berdasarkan Durasi 
             Lampu Merah . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47

Gambar 5.1   Prototipe Desain Rekayasa Lampu Lalu Lintas dengan Penghitung Waktu 
             Mundur  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52
```

> [!TIP]
> Label sebaiknya tidak perlu dimunculkan dalam Daftar Gambar, Tabel, Kode, atau Lampiran. Bila halaman sudah tertulis "Daftar Gambar", isi di dalamnya sudah pasti berhubungan dengan gambar sehingga nomor sisipan seperti 2.1 tanpa tambahan tulisan "Gambar" sudah jelas maksudnya.
>
> Abaikan saran ini jika bertentangan dengan gaya selingkung atau arahan pembimbing.



<h1 align="center">Penyetelan <i>Font/Typeface</i></h1>



## Pilihan Huruf Utama (Roman) --- `mainfont`

> [!NOTE]
> Huruf utama dapat disetel dengan lebih leluasa menggunakan `lualatex`. Jika menggunakan `pdflatex`, Anda tetap bisa mengganti huruf utama, namun pilihannya akan digantikan dengan yang paling mendekati & kompatibel untuk `pdflatex`.
>
> | Huruf di `lualatex`         | Pengganti untuk `pdflatex` |
> |:----------------------------|:---------------------------|
> | Times Roman/Times New Roman | New TX                     |
> | XITS                        | New TX                     |

Huruf roman digunakan sebagai huruf utama dalam dokumen. Pengaturan ini juga ikut mengubah huruf matematika (_math mode_) supaya tetap serasi dengan huruf utama.

### _Times Roman atau Times New Roman_ --- `times` <img alt="Tersedia di Win 7" src="https://img.shields.io/badge/Tersedia%20di-Windows%207-%2399B4D1?style=flat-square"> <img alt="Tersedia di Mac" src="https://img.shields.io/badge/Tersedia%20di-Mac-silver?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>mainfont=times</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=times, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Times New Roman" src="https://github.com/user-attachments/assets/9535612f-10c3-4519-bf4f-4dcacae29f80" />
</p>

> [!CAUTION]
> Beberapa layanan LaTeX _online_ tidak memiliki _typeface/font_ Times New Roman yang seharusnya, yang menyebabkan _ligature_-nya tidak bekerja. Saat ini, layanan LaTeX _online_ yang memiliki TNR ber-_ligature_ adalah **TeX Page**.
> 
> <p align="center">
> <img width="60%" src="https://github.com/user-attachments/assets/d11a798f-bf9d-41b3-8d89-1f74b8597b48" />
> </p>
> 
> Jika hasil kompilasinya menunjukkan huruf `fi` yang bertabrakan (seperti gambar di atas), sebaiknya ganti dengan _typeface/font_ alternatif yang serupa (TeX Gyre Termes, XITS) atau gunakan mesin `pdflatex`.

</details>

### _TeX Gyre Termes_ --- `tex-gyre-termes` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

Huruf alternatif yang mirip dengan Times Roman atau Times New Roman.

<details>
<summary><b>Cara Pakai:</b> <code>mainfont=tex-gyre-termes</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=tex-gyre-termes, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font TeX Gyre Termes" src="https://github.com/user-attachments/assets/6a1ad8f8-e41a-4186-8185-92b8932c441d" />
</p>

</details>

### _XITS_ --- `xits` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

> [!NOTE]
> XITS merupakan huruf berjenis _Open Type_ yang hanya bisa digunakan untuk `lualatex`.

Huruf pengembangan lanjutan untuk simbol matematika, masih menjadi alternatif & mirip dengan Times Roman/Times New Roman.

<details>
<summary><b>Cara Pakai:</b> <code>mainfont=xits</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=xits, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~^
```

<p align="center">
<img alt="Font XITS" src="https://github.com/user-attachments/assets/61f63a8d-7311-4b39-98a3-90b7360a24b3" />
</p>

</details>

### _Garamond_ --- `garamond` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

> [!NOTE]
> Huruf Garamond pada _template_ ini digantikan dengan EB Garamond.
>
> <details>
> <summary><i>Mengapa template ini tidak memakai Garamond bawaan komputer Windows?</i></summary>
>
> Huruf Garamond tampak seperti huruf rusak saat ditulis dengan _italic_ dan bersanding dengan huruf kapital. Hal ini bisa terjadi karena sejarah dan filosofi yang cukup panjang. Anda juga bisa mengetahuinya di [Why is Garamond Italic all wonky?](https://graphicdesign.stackexchange.com/questions/47050/why-is-garamond-italic-all-wonky/48395#48395)
>
> <table>
> <thead>
>   <tr>
>     <th>Garamond</th>
>     <th>EB Garamond</th>
>   </tr>
> </thead>
> <tbody>
>   <tr>
>     <td>
>       <img width="300" alt="Garamond Biasa" src="https://github.com/user-attachments/assets/1126fd44-205c-4102-8adb-01a348951008" />
>     </td>
>     <td>
>       <img width="300" alt="EB Garamond" src="https://github.com/user-attachments/assets/0568d317-d2f4-4da6-8f12-41474fd68a01" />
>     </td>
>   </tr>
> </tbody>
> </table>
>
> </details>

<details>
<summary><b>Cara Pakai:</b> <code>mainfont=garamond</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=garamond, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font EB Garamond" src="https://github.com/user-attachments/assets/c997e81b-50fb-4aa0-afe0-6e89f6642090" />
</p>

</details>

### _Libertinus atau Libertine_ --- `libertinus` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>mainfont=libertinus</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[mainfont=libertinus, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Libertine Serif & Math" src="https://github.com/user-attachments/assets/a9d59117-61d1-4d6d-9b8d-e485d07a5e00" />
</p>

</details>

### _Computer Modern Roman atau Latin Modern Roman_ --- `mainfont` _Tidak Digunakan_ <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

Computer Modern Roman atau Latin Modern Roman merupakan huruf utama dan huruf matematika bawaan LaTeX. Untuk memakainya, Anda tidak perlu menggunakan setelan `mainfont` dalam _document class_-nya.

**Contoh Penyetelan**

```latex
\documentclass[seccaps]{artikelmakalah}
%              ^~~~~~^
%              Tidak ada mainfont
```

<p align="center">
<img alt="Font Computer Modern Roman" src="https://github.com/user-attachments/assets/2415b0d1-05ca-4892-9e36-6ff9a5de8df5" />
</p>

### _Setel Sendiri_ --- `mainfont` _Tidak Digunakan_

> [!NOTE]
> Panduan memilih huruf utama manual hanya untuk `lualatex`.

Jika semua pilihan huruf roman di atas kurang sesuai dengan selera Anda, Anda dapat menyetelnya dengan menggunakan `\setmainfont`.

#### Pengaturan _Main Font_ Sederhana

Penulisan perintah `\setmainfont` sederhana dapat digunakan jika huruf yang ingin Anda gunakan dijamin:

- Memiliki _ligature_ dasar untuk menangani tabrakan huruf `fi`, `ff`, `fj`, `fl`, dan `fk`.
- Memiliki varian lengkap untuk _Bold_, _Italic_, dan _Bold Italic_. Jika tidak ada varian _Italic_, biasanya huruf hanya akan dimiringkan (_slanted_) saja saat Anda menggunakan huruf _italic_.
- Memiliki ketebalan lengkap untuk versi biasa dan _Bold_.
- Memiliki ukuran huruf (misal 12 pt) yang tidak akan kebesaran dari Times New Roman, Computer Modern Roman, atau Latin Modern Roman.

> **_Syntax_**
> 
> ```latex
> \setmainfont{NAMA_HURUF}
> ```
>
> **_Syntax_ Lain yang Disarankan untuk Menyeragamkan Ukuran Huruf**
> 
> ```latex
> \setmainfont[Scale=MatchLowercase]{NAMA_HURUF}
> ```
>
> - Ganti `NAMA_HURUF` dengan nama _font/typeface_ yang mau Anda gunakan.
> - Setelan `Scale=MatchLowercase` digunakan untuk menyeragamkan huruf utama dengan huruf lain berdasarkan tinggi huruf kecilnya.

**Contoh**

Misalnya ingin menggunakan huruf Georgia dari bawaan komputer Windows. Georgia pada ukuran 12 pt masih kebesaran dibandingkan Computer Modern Roman pada ukuran yang sama, maka cara mengaturnya adalah:

```latex
\setmainfont[Scale=MatchLowercase]{Georgia}
```

#### Pengaturan _Main Font_ Lanjutan

> **_Syntax_**
> 
> ```latex
> \setmainfont[SETELAN_TAMBAHAN]{NAMA_HURUF}
> ```
> 
> `NAMA_HURUF` diisi dengan nama _font/typeface_ yang ingin Anda pakai.
>
> `SETELAN_TAMBAHAN` dapat diisi dengan pengaturan ini:
>
> Ukuran
>
> - `Scale` untuk mengatur skala/besaran ukuran huruf. Dapat diisi dengan:
>   - Nomor faktor desimal dari `0` hingga bebas. `1` sebagai ukuran asli (100%).
>   - `MatchLowercase` untuk menyamai dengan tinggi huruf kecil _font/typeface_ lain.
>   - `MatchUppercase` untuk menyamai dengan tinggi huruf kapital _font/typeface_ lain.
>
> Variasi _Style_
>
> - `BoldFont` untuk memetakan _font_ khusus varian _Bold_. Biasanya diisi dengan nama _font/typeface_ yang berakhiran `Bold`.
> - `ItalicFont` untuk memetakan _font_ khusus varian _Italic_ (huruf miring sejati). Biasanya diisi dengan nama _font/typeface_ yang berakhiran `Italic`.
> - `BoldItalicFont` untuk memetakan _font_ khusus varian _Bold Italic_. Biasanya diisi dengan _font/typeface_ yang berakhiran `Bold Italic`
> - `SlantedFont` untuk memetakan _font_ khusus varian _Slanted_ (huruf miring dipaksa). Biasanya diisi dengan nama _font/typeface_ yang berakhiran `Slanted`.
>
> _OpenType_
>
> - `Numbers` untuk mengatur _style_ nomor. Dapat diisi dengan 2 pilihan di bawah ini:
>   <details>
>   <summary>Gambaran Jenis <i>Style</i> Nomor</summary>
>   <img width="500" alt="Ragam Style Nomor" src="https://github.com/user-attachments/assets/cac5d44f-7879-4bd8-ad1b-34ec5c3a8f3b" />
>   </details>
>
>   - `Proportional`: Lebar angka 0-9 bervariasi.
>   - `Tabular`: Lebar angka 0-9 dibuat sama, lumrah digunakan untuk menulis angka dalam tabel.
>   - `Lining`: Angka 0-9 memiliki ukuran dan posisi ketinggian yang sama.
>   - `OldStyle`: Angka memiliki ukuran dan posisi ketinggian yang beragam, biasanya 345 lebih besar dan agak ambles ke bawah.
>
> - `Ligatures` untuk menyambungkan 2-3 huruf agar tidak terlihat bertabrakan. Dapat diisi dengan:
>   - `TeX`: _Ligature_ LaTeX untuk mengganti `--` menjadi _en-dash_ dan `---` menjadi _em-dash_, biasanya sudah aktif otomatis.
>   - `Common`: _Ligature_ biasa untuk menyambungkan `fi` dan `fl`.
>   - `Rare`: _Ligature_ tambahan untuk menyambungkan `Th`, `Tl`, dan lainnya.
>
> - `Style` untuk mengatur _stylistic_ huruf. Dapat diisi dengan:
>   - `Alternate`: _Stylistic alternate_ dengan mengganti beberapa huruf menjadi bentuk lain
>     <details>
>     <summary>Gambaran <i>Stylistic Alternate</i></summary>
>     <img width="600" alt="Stylistic Alternate" src="https://github.com/user-attachments/assets/63b025ff-313e-4cb1-aee1-c5882517f406" />
>     </details>
>
> Efek
>
> - `Color=HEXCODE` untuk mengatur warna huruf. `HEXCODE` diisi dengan nomor warna HEX tanpa tanda `#`.
> - `Opacity` untuk mengatur kepekatan. Diisi dengan persentase dari `0.0` (transparan) hingga `1.0` (pekat).
> - `FakeSlant` untuk memiringkan paksa huruf jika tidak ada varian _Italic_. Diisi dengan faktor, `0.0` berarti tegak.

**Contoh yang Sudah Ada**

Pengaturan huruf Times New Roman bawaan komputer yang disiapkan _template_ ini memiliki isi `\setmainfont` seperti di bawah ini untuk mengaktifkan _ligature_. Pada LibreOffice, _ligature_ huruf ini dapat diaktifkan dengan menambah `:dlig` di belakang nama `Times New Roman` menjadi `Times New Roman:dlig`.

```latex
\setmainfont[Ligatures=Rare]{Times New Roman}
```



## Pilihan Huruf _Sans Serif_ --- `sansfont`

> [!NOTE]
> Huruf _sans serif_ dapat disetel dengan lebih leluasa menggunakan `lualatex`. Jika menggunakan `pdflatex`, Anda tetap bisa mengganti huruf _sans serif_, namun pilihannya akan digantikan dengan yang paling mendekati & kompatibel untuk `pdflatex`.
>
> | Huruf di `lualatex` | Pengganti untuk `pdflatex` |
> |:--------------------|:---------------------------|
> | Aptos               | Source Sans Pro            |
> | Calibri             | Carlito                    |

Huruf _sans serif_ biasanya digunakan untuk _heading_, judul, langkah-langkah, atau bagian lain agar teksnya tidak bercampur dengan narasi.

### _Aptos_ --- `aptos`

Huruf bawaan yang dipilih pada Microsoft Office versi terbaru.

> [!NOTE]
> Aptos hanya tersedia dalam Microsoft Office _Cloud_. Jika memakai `lualatex`, Aptos harus diinstal sendiri di komputer.
>
> <details>
> <summary>Panduan pemasangan ke komputer</summary>
>
> 1. Kunjungi https://www.microsoft.com/en-us/download/details.aspx?id=106087 atau langsung saja klik [Download Aptos](https://download.microsoft.com/download/8/6/0/860a94fa-7feb-44ef-ac79-c072d9113d69/Microsoft%20Aptos%20Fonts.zip).
> 2. Buka _archive_ Aptos yang sudah di-_download_.
> 3. Ekstrak semua isinya ke tempat sementara (bebas).
> 4. Instal
>    - Windows: Pilih semua, klik dua kali atau tekan `ENTER` hingga _font installer_ muncul, klik <img height="16" src="https://github.com/user-attachments/assets/f0aa705c-ee2a-4cb3-88a0-280a86e4537d" /> **_Install_**.
>    - Mac: Pilih semua, klik kanan, lalu pilih **_Install_** dari _context menu_.
>    - Linux:
>      ```bash
>      sudo mkdir /usr/share/fonts/Windows
>      sudo mv /TEMPAT/EKSTRAK/SEMENTARA /usr/share/fonts/Windows
>      fc-cache -f -v
>      ```
> </details>

<details>
<summary><b>Cara Pakai:</b> <code>sansfont=aptos</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[sansfont=aptos, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~^
```

<p align="center">
<i>Preview menyusul. Menunggu sukarelawan untuk mengkompilasi template di komputer Windows (10/11)</i>
</p>

</details>

### _Calibri_ --- `calibri` <img alt="Tersedia di Win 7" src="https://img.shields.io/badge/Tersedia%20di-Windows%207-%2399B4D1?style=flat-square">

Huruf bawaan yang dipilih pada banyak versi Microsoft Office terdahulu.

<details>
<summary><b>Cara Pakai:</b> <code>sansfont=calibri</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[sansfont=calibri, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Calibri" src="https://github.com/user-attachments/assets/6142e320-e543-41d4-9cba-6f8d96a9dcf3" />
</p>

</details>

### _Alegreya Sans_ --- `alegreya` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>sansfont=alegreya</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[sansfont=alegreya, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Alegreya Sans" src="https://github.com/user-attachments/assets/69d1fff8-6bb4-47b8-81d5-5bf91f84074e" />
</p>

</details>

### _Noto Sans_ --- `noto` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>sansfont=noto</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[sansfont=noto, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Noto Sans" src="https://github.com/user-attachments/assets/fb75d5d4-634d-4070-9148-aa318a9feb91" />
</p>

</details>

### _Computer Modern Sans/Latin Modern Sans_ --- `sansfont` _Tidak Digunakan_ <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

> [!NOTE]
> Huruf _sans serif_ ini tidak memiliki varian khusus _Italic_. Saat menggunakan huruf _italic_, huruf akan dimiringkan paksa (_slanted_).

**Contoh Penyetelan**

```latex
\documentclass[mainfont=times, seccaps]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada sansfont
```

<p align="center">
<img alt="Font Latin Modern Sans" src="https://github.com/user-attachments/assets/53561adb-79c9-45f6-a3eb-f7770d325a8f" />
</p>



## Pilihan Huruf _Mono_ --- `monofont`

> [!NOTE]
> Huruf _monospace_ dapat disetel dengan lebih leluasa menggunakan `lualatex`. Jika menggunakan `pdflatex`, Anda tetap bisa mengganti huruf _monospace_, namun pilihannya akan digantikan dengan yang paling mendekati & kompatibel untuk `pdflatex`.
>
> | Huruf di `lualatex` | Pengganti untuk `pdflatex` |
> |:--------------------|:---------------------------|
> | Courier New         | Courier                    |
> | Consolas            | Inconsolata                |
> | JetBrains Mono      | Bera Mono                  |

Huruf _monospace_ digunakan untuk menulis kode pemrograman (_source code_), _syntax_, alamat URL/_website_, nama _file_, direktori _folder_, atau perintah terminal. Lebar hurufnya berukuran sama sehingga sangat membantu agar kode atau teks yang "penting" mudah dibaca.

### _Courier New_ --- `courier-new` <img alt="Tersedia di Win 7" src="https://img.shields.io/badge/Tersedia%20di-Windows%207-%2399B4D1?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>monofont=courier-new</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[monofont=courier-new, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Courier New" src="https://github.com/user-attachments/assets/43e15503-ee9c-4218-879b-a3fc8f7736ae" />
</p>

</details>

### _Consolas_ --- `consolas` <img alt="Tersedia di Win 7" src="https://img.shields.io/badge/Tersedia%20di-Windows%207-%2399B4D1?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>monofont=consolas</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[monofont=consolas, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Consolas" src="https://github.com/user-attachments/assets/99137cb3-36db-4ccd-9d57-90bec37b7e3a" />
</p>

</details>

### _Cascadia Mono_ --- `cascadia` <img alt="Tersedia di Win 11" src="https://img.shields.io/badge/Tersedia%20di-Windows%2011-%230078D4?style=flat-square">

> [!TIP]
> Huruf Cascadia Code dan Cascadia Mono juga tersedia sepaket dengan Windows Terminal. Anda dapat memperoleh Cascadia Mono di Windows 10 dengan menginstal Windows Terminal.

<details>
<summary><b>Cara Pakai:</b> <code>monofont=cascadia</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[monofont=cascadia, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Cascadia Mono" src="https://github.com/user-attachments/assets/42611019-0d9e-4f01-ba29-dee599295e6a" />
</p>

</details>

### _Fira Mono_ --- `fira` <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

<details>
<summary><b>Cara Pakai:</b> <code>monofont=fira</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[monofont=fira, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~^
```

<p align="center">
<img alt="Font Fira Mono" src="https://github.com/user-attachments/assets/75b5283c-13ac-4a18-bd26-8c53ea5965f6" />
</p>

</details>

### _JetBrains Mono_ --- `jetbrains`

> [!IMPORTANT]
> Jika memakai `lualatex`, JetBrains Mono harus diinstal sendiri di komputer.
>
> <details>
> <summary>Panduan pemasangan ke komputer</summary>
>
> 1. Kunjungi https://www.jetbrains.com/lp/mono/ atau langsung saja klik [Download JetBrains Mono](https://download.jetbrains.com/fonts/JetBrainsMono-2.304.zip).
> 2. Buka _archive_ JetBrains Mono yang sudah di-_download_.
> 3. Ekstrak semua isinya ke tempat sementara (bebas).
> 4. Instal
>    - Windows: Pilih semua, klik dua kali atau tekan `ENTER` hingga _font installer_ muncul, klik <img height="16" src="https://github.com/user-attachments/assets/f0aa705c-ee2a-4cb3-88a0-280a86e4537d" /> **_Install_**.
>    - Mac: Pilih semua, klik kanan, lalu pilih **_Install_** dari _context menu_.
>    - Linux:
>      ```bash
>      sudo mkdir /usr/share/fonts/JetBrains
>      sudo mv /TEMPAT/EKSTRAK/SEMENTARA /usr/share/fonts/JetBrains
>      fc-cache -f -v
>      ```
> </details>

<details>
<summary><b>Cara Pakai:</b> <code>monofont=jetbrains</code></summary>

**Contoh Penyetelan**

```latex
\documentclass[monofont=jetbrains, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~^
```

<p align="center">
<img width="1114" height="671" alt="image" src="https://github.com/user-attachments/assets/322709a4-f3f3-4839-8111-a053d0200ddc" />
</p>

</details>

### _Latin Modern Mono_ --- `monofont` _Tidak Digunakan_ <img alt="Tersedia di Distribusi LaTeX" src="https://img.shields.io/badge/Tersedia%20di-Dist.%20LaTeX-orange?style=flat-square">

**Contoh Penyetelan**

```latex
\documentclass[seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada monofont
```

<p align="center">
<img alt="Font Latin Modern Mono" src="https://github.com/user-attachments/assets/def2cc3a-bb5d-473c-8dcb-e46b12b29578" />
</p>



<h1 align="center">Penyetelan Tipografi</h1>



## Jarak _Indent_ --- `indent`

Jarak menjorok baris pertama paragraf dapat diatur dengan menggunakan `indent`. Dengan mengatur jarak _indent_ paragraf, maka Anda juga ikut mengatur jarak spasi nomor _heading_ dengan judul _heading_ untuk jenis _Alphanumeric_.

> **Nilai Bawaan**
>
> Jika `indent` tidak disetel, ukurannya menggunakan 1,25 cm (`1.25cm`).

**Cara Pakai**

Diisi dengan satuan ukuran seperti:
- `em`: Lebar huruf "M" atau lebar satu huruf.
- `cm`: Centimeter
- `in`: Inci
- `pt`: _Point_

```latex
indent=1.27cm
```
```latex
indent=0.5in
```
```latex
indent=5em
```
```latex
indent=50pt
```

**Contoh Penyetelan**

```latex
\documentclass[indent=1cm]{artikelmakalah}
```

> [!TIP]
> Ukuran _indent_ yang umum dipakai biasanya seperti ini:
> - `0.5in` atau `1.27cm` seperti standar APA _Style_ dan karya tulis pada umumnya.
> - `1cm` seperti format jurnal ilmiah, makalah, atau panduan penulisan spesifik dari institusi tertentu.
> - `0.6cm`-`0.8cm` bila ingin membuat paragrafnya terlihat lebih padat.



## _Link URL_ dengan Huruf Roman --- `urlroman`

_Link_ atau URL pada LaTeX biasanya menggunakan huruf _monospace_ supaya teksnya mudah diketik kembali saat dilihat dari media tercetak.

`urlroman` digunakan untuk memaksa _link_ atau URL menggunakan huruf utama.

> [!TIP]
> Ada baiknya _link_/URL tetap ditampilkan dengan huruf _monospace_ agar memudahkan orang membaca teks dari kertas atau layar untuk diketikkan kembali. Huruf _monospace_ juga disarankan untuk menulis alamat _email_.
>
> _Masih belum yakin?_ Coba lihatlah perbandingan ini manakah teks yang paling ramah untuk diteliti, dari huruf besar, huruf kecil, angka, dan tanda baca.
>
> | Teks Normal | Teks _Monospace_ |
> |:------------|:-----------------|
> | https://mainnyahebat.l1l1nterang.net | `https://mainnyahebat.l1l1nterang.net` |
> | yoeruSandaru0OlI1_76-9C@emailpribadi.co | `yoeruSandaru0OlI1_76-9C@emailpribadi.co` |

<details>
<summary><b>Tanpa <code>urlroman</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada urlroman
```

<p align="center">
<img alt="URL Roman Disabled" src="https://github.com/user-attachments/assets/4e3bb860-09b5-49d1-ade1-5b067baa789a" />
</p>
</details>

<details>
<summary><b>Dengan <code>urlroman</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[urlroman, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~^
```

<p align="center">
<img alt="URL Roman Enabled" src="https://github.com/user-attachments/assets/3e88c032-1987-44ef-94c6-8e608d664cd1" />
</p>
</details>



## _Microtype_ --- `microtype`

_Microtype_ berhubungan dengan mikrotipografi (atau tipografi detail) untuk mengoptimalkan spasi antar-huruf, tanda baca, dan baris agar pas. Pas yang dimaksud di antaranya:
- Kata-kata yang menjadi muat lebih banyak dalam paragraf atau baris sehingga tidak keseringan dipenggal
- Pinggiran kanan paragraf yang dibuat lebih merata dengan menggeser tanda baca agak keluar dari margin

Anda dapat melihat gambaran _microtype_ di bawah ini. Sebelah kiri tidak menggunakan _microtype_ dan sebelah kanan menggunakan _microtype_.

<p align="center">
<img alt="Microtype Comparison" src="https://github.com/user-attachments/assets/5fa54bc7-95ff-465f-9d94-836dd7e7d55c" />
</p>

<p align="center">Sumber: <a href="https://setyourtext.com/en/blog/microtypography">Set your Text</a></p>

> [!CAUTION]
> - Karena _microtype_ mengoptimalkan spasi kata untuk mencegah ruang kosong berlebih, panjang dokumen Anda bisa menyusut. Hal ini perlu diwaspadai jika Anda mengejar batas minimal halaman pengerjaan tugas, makalah, atau skripsi.
> - Waktu kompilasi bisa lebih lama, kurang cocok digunakan saat Anda masih mengerjakan dokumen. Gunakanlah _microtype_ saat dokumen Anda sudah selesai (_final_) dan siap diserahkan.



<h1 align="center">Penyetelan Lampiran</h1>



## Daftar Lampiran --- `listappendix`

Halaman lampiran biasanya tampil di Daftar Isi pada posisi paling akhir. Setiap lampiran dimasukkan sebagai bab tersendiri dengan nama bab Lampiran A, Lampiran B, dan seterusnya; namun ada pula yang harus dimasukkan menjadi subbab dan babnya diberi nama yang pas untuk mewakili semua subbab di bawahnya. Tergantung pada aturan kampus.

```
...
BAB IV   HASIL DAN PEMBAHASAN
   A   Hasil . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26
   B   Pembahasan  . . . . . . . . . . . . . . . . . . . . . . . . . . . 31
BAB V   PENUTUP                                                          44
   A   Kesimpulan  . . . . . . . . . . . . . . . . . . . . . . . . . . . 44
   B   Saran dan Rekomendasi . . . . . . . . . . . . . . . . . . . . . . 44
DAFTAR PUSTAKA                                                           46
LAMPIRAN A   INSTRUMEN PENELITIAN                                        47
LAMPIRAN B   DATA DAN HASIL TABULASI                                     49
LAMPIRAN C   HASIL ANALISIS STATISTIK                                    54
LAMPIRAN D   DOKUMENTASI DAN PERIZINAN                                   58
```

Pedoman penyusunan skripsi Universitas Terbuka menggunakan Daftar Lampiran yang ditempatkan sebelum menyentuh Bab 1. Semua lampiran didaftarkan dalam Daftar Lampiran dan disingkirkan dari Daftar Isi. Anda dapat menggunakan `listappendix` untuk menggunakan Daftar Lampiran mengikuti pedoman ini.

```
                              DAFTAR LAMPIRAN

A   Instrumen Penelitian . . . . . . . . . . . . . . . . . . . . . . . . 47
B   Data dan Hasil Tabulasi  . . . . . . . . . . . . . . . . . . . . . . 49
C   Hasil Analisis Statistik . . . . . . . . . . . . . . . . . . . . . . 54
D   Dokumentasi dan Perizinan  . . . . . . . . . . . . . . . . . . . . . 58
```

Jika menggunakan `showlabelname`, Daftar Lampirannya berisi seperti ini:

```
                              DAFTAR LAMPIRAN

Lampiran A   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . . 47
Lampiran B   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . . . 49
Lampiran C   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . . 54
Lampiran D   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . . . 58
```



## Judul Lampiran Dua Baris --- `appnewline`

Judul lampiran pada _template_ bawaan menggunakan format sebaris yang dipisah dengan titik dua. Jika kurang suka, Anda dapat menggunakan `appnewline` untuk membuat nama bab lampiran menjadi dua baris seperti format bab yang sudah ada.

<details>
<summary><b>Tanpa <code>appnewline</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada appnewline
```

<p align="center">
<img alt="Appendix Newline Disabled" src="https://github.com/user-attachments/assets/4059e970-c731-457e-8ade-ad079bd378ea" />
</p>
</details>


<details>
<summary><b>Dengan <code>appnewline</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[appnewline, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~^
```

<p align="center">
<img alt="Appendix Newline Enabled" src="https://github.com/user-attachments/assets/ba197d5a-1b8d-425c-ab5f-538dab9eda13" />
</p>
</details>



## Urutan Lampiran dengan Nomor Arab --- `appnumarabic`

Urutan lampiran bawaan LaTeX menggunakan huruf (ABCDE). `appnumarabic` dapat digunakan untuk mengubah agar urutan lampiran menggunakan angka (12345), seperti contoh tesis atau skripsi terdahulu yang tersimpan dalam repositori Universitas Terbuka.

<details>
<summary><b>Tanpa <code>appnumarabic</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[showlabelname, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^
%              Tidak ada appnumarabic
```

<p align="center">
<img alt="Appendix Number Alphabet" src="https://github.com/user-attachments/assets/4059e970-c731-457e-8ade-ad079bd378ea" />
</p>

```
                              DAFTAR LAMPIRAN

Lampiran A   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . . 47
Lampiran B   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . . . 49
Lampiran C   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . . 54
Lampiran D   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . . . 58
```
</details>


<details>
<summary><b>Dengan <code>appnumarabic</code></b></summary>

**Contoh Penyetelan**

```latex
\documentclass[appnumarabic, showlabelname, seccaps, mainfont=times]{artikelmakalah}
%              ^~~~~~~~~~~^
```

<p align="center">
<img alt="Appendix Number Arabic" src="https://github.com/user-attachments/assets/613c471c-9b97-4175-a7ff-5b52ff4f6b80" />
</p>

```
                              DAFTAR LAMPIRAN

Lampiran 1   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . . 47
Lampiran 2   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . . . 49
Lampiran 3   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . . 54
Lampiran 4   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . . . 58
```
</details>



## Format Nomor Halaman Lampiran --- `apppagenum`

### _Nomor Arab Berlanjut_ --- `arabic` _atau_ `apppagenum` _Tidak Digunakan_

Hanya format nomor halaman biasa. Misalnya Daftar Pustaka berada di halaman 46, maka Lampiran A atau Lampiran 1 bernomor halaman 47.

```
Lampiran 1   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . . 47
Lampiran 2   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . . . 49
Lampiran 3   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . . 54
Lampiran 4   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . . . 58
```

### _Nomor Arab Ulang dari Satu_ --- `arabicone`

Nomor kembali diulang dari 1. Misalnya Daftar Pustaka berada di halaman 46, maka nomor halaman Lampiran A atau Lampiran 1 diulang dari 1.

```
Lampiran 1   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . .  1
Lampiran 2   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . . .  3
Lampiran 3   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . .  8
Lampiran 4   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . . . 12
```

### _Romawi Kecil_ --- `roman`

Nomor halaman lampiran menggunakan romawi kecil seperti halaman depan (_front matter_). Dapat digunakan jika lampiran dianggap sebagai _back matter_. Misalnya Daftar Pustaka berada di halaman 46, maka nomor halaman Lampiran A atau Lampiran 1 adalah i.

```
Lampiran 1   Instrumen Penelitian  . . . . . . . . . . . . . . . . . . .  i
Lampiran 2   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . .  iii
Lampiran 3   Hasil Analisis Statistik  . . . . . . . . . . . . . . . . viii
Lampiran 4   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . .  xii
```

### _Gabungan Nomor Lampiran dan Halaman_ --- `gabungan`

Nomor halaman lampiran dibuat dengan menggabungkan nomor lampiran (Lampiran ABCD atau 1234) dengan jumlah halaman yang digunakan dari lampiran tersebut. Misalnya Lampiran A berjumlah 3 halaman, maka nomor halamannya adalah A-1, A-2, dan A-3. Saat berlanjut ke Lampiran B, nomornya menjadi B-1.

```
Lampiran 1   Instrumen Penelitian  . . . . . . . . . . . . . . . . . .  A-1
Lampiran 2   Data dan Hasil Tabulasi . . . . . . . . . . . . . . . . .  B-1
Lampiran 3   Hasil Analisis Statistik  . . . . . . . . . . . . . . . .  C-1
Lampiran 4   Dokumentasi dan Perizinan . . . . . . . . . . . . . . . .  D-1
```



<h1 align="center">Sitasi & Referensi</h1>



## Pemakaian Pengolah Bibliografi BibLaTeX --- `biblatex`

Selayaknya LaTeX yang menjadi penerus modern dari TeX, ada pula mesin pengolah `.bib` BibLaTeX yang lebih modern dan hampir ditujukan untuk menggantikan BibTeX. Sayangnya hanya _"hampir"_ karena pihak penerbit sudah sejak lama menggunakan BibTeX, serta tidak semuanya bersedia memasang BibLateX dan Biber. Aturan mengenai kapan saat yang pas untuk memakai BibLaTeX kira-kira seperti ini:

> Anda dibolehkan memakai BibLaTeX jika karya tulisnya mulai dibuat dengan tangan Anda sendiri, dihasilkan dengan perangkat sendiri, dan hanya diserahkan dalam hasil jadinya saja (PDF). Akan tetapi, jangan coba-coba pakai BibLaTeX jika pada akhirnya Anda disuruh menyerahkan transkrip LaTeX untuk diterbitkan.

> [!IMPORTANT]
> BibLaTeX membutuhkan Biber sebagai _backend_ pemrosesnya. Pastikan Anda memiliki Biber di distribusi LaTeX dan mengatur di _LaTeX editor_ agar _bibliography manager_-nya memakai Biber.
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



## Pilihan Gaya Referensi --- `bibstyle`

Sebagian besar karya tulis biasanya menggunakan _APA style_, dengan edisi terbaru APA 7. Namun ada kalanya juga gaya selingkung yang masih setia dengan APA 6, termasuk Universitas Terbuka (berdasarkan pedoman MKKI4450). Pada _template_ ini, gaya sitasi dan referensi yang dipilih adalah APA 6 sebagai bawaan (mesin BibTeX). Opsi `bibstyle` menentukan gaya selingkungnya, sementara opsi `biblatex` (terpisah) menentukan mesin pemrosesnya.

> [!NOTE]
> Penjelasan lengkap soal BibTeX vs BibLaTeX, perbedaan _entry_/_field_, serta seluruh perintah sitasi (`\citeA`, `\citet`, `\textcite`, dst.) ada di halaman [Daftar Pustaka & Referensi Silang](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Daftar-Pustaka-%26-Referensi-Silang). Bagian ini hanya merangkum opsi `bibstyle`/`biblang` di _document class_.

### _American Psychological Association 6th Edition_ --- `bibstyle=apa6`

Format lawas yang dirilis tahun 2009 dan masih banyak dipakai meski sudah ada versi baru. APA 6 biasa dipakai untuk karya tulis yang berhubungan dengan ilmu sosial, psikologi, bisnis, dan pendidikan. Ini adalah gaya bawaan _template_, memakai mesin BibTeX dengan _file_ gaya `apacite`.

**Contoh Hasil**

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/8530ae9a-37f8-4b9b-8e49-0c28221808c8" />
</p>

### _American Psychological Association 7th Edition_ --- `bibstyle=apa`

> [!NOTE]
> APA 7 tidak didukung oleh `apacite`, sehingga hanya bisa diperoleh dengan menambahkan setelan `biblatex` (mesin BibLaTeX) bersamaan dengan `bibstyle=apa`. Tanpa `biblatex`, gaya selingkungnya akan otomatis kembali ke APA 6.

Edisi yang terbaru sejak 2019 untuk menyederhanakan aturan dari APA 6 dan dibuat lebih sah untuk dipakai merujuk media di era digital.

**Contoh Hasil**

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/78a239ab-ce26-4b11-a11d-cad4d8ebc647" />
</p>

### _Institute of Electrical and Electronics Engineers_ --- `bibstyle=ieee`

Gaya sitasi dan referensi yang dipakai untuk menulis karya tulis yang berhubungan dengan teknik dan teknologi, seperti teknik elektro, ilmu komputer, teknologi informasi, dan robotika. Ada dua jalur pemrosesan:

- **Tanpa `biblatex`** (mesin BibTeX): memakai _file_ gaya `IEEEtranN` bersama paket `natbib`, sehingga tetap bisa menyebut nama penulis dalam sitasi naratif (mis. "Sucipto [1]") meski daftar pustaka tetap bernomor.
- **Dengan `biblatex`** (mesin BibLaTeX): memakai `style=ieee` bawaan BibLaTeX, dengan `natbib=true` tetap aktif sehingga perintah `natbib` (`\citet`, `\citep`, dst.) tetap bisa dipakai berdampingan dengan perintah _native_ BibLaTeX (`\textcite`, `\parencite`, dst.).

**Contoh Hasil**

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/96f4a9fb-7982-4fcd-90e2-ca7d7fe16720" />
</p>



## Bahasa Istilah Sitasi & Referensi --- `biblang`

### _Bahasa Inggris (Asli) --- Setelan_ `biblang` _Tidak Dipakai_

Gaya sitasi yang asli sebenarnya berbahasa Inggris. 

### _Bahasa Campuran Inggris dan Indonesia_ --- `biblang=campuran`

Bahasa Campuran pada _template_ ini mempertahankan istilah yang lebih lumrah disebut dalam bahasa aslinya. Istilah _et al_ tetaplah _et al_, begitu pula untuk _Editor_, _Slide_, _Online_, _Podcast_, dan lainnya.

<details>
<summary>Tabel Terjemahan</summary>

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

</details>

### _Bahasa Indonesia_ --- `biblang=indonesia`

Versi Bahasa Indonesia di _template_ ini akan penggunakan padanan Bahasa Indonesia untuk semua singkatan dan istilahnya. Istilah _et al._ menjadi dkk., lalu _Editor_ menjadi Penyunting (disingkat menjadi penyunt.), _Slide_ menjadi Salindia, _Online_ menjadi Daring, _Podcast_ menjadi Siniar, dan seterusnya.

<details>
<summary>Tabel Terjemahan</summary>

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

</details>



<p align="center">
<img width="250" alt="Kucing Pasir Proyek" src="https://github.com/user-attachments/assets/336a366c-9603-40de-8e9b-50e223eca2c7" />
</p>
