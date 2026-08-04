> [!IMPORTANT]
> Penyederhanaan setelan ini hanya ada untuk _template_ versi 2.

<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/c64ff792-0b25-40e0-bd22-fb418434a8ca" />
</picture>
Pengantar
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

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

<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/c64ff792-0b25-40e0-bd22-fb418434a8ca" />
</picture>
Penyetelan Dasar
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>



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



## Pilihan Huruf Utama (Roman) --- `mainfont`

> [!NOTE]
> Huruf utama dapat disetel dengan lebih leluasa menggunakan `lualatex`. Jika menggunakan `pdflatex`, Anda tetap bisa mengganti huruf utama, namun pilihannya akan digantikan dengan yang paling mendekati & kompatibel untuk `pdflatex`.
>
> - Times Roman atau Times New Roman --> New TX
> - XITS --> New TX

Huruf roman digunakan sebagai huruf utama dalam dokumen. Pengaturan ini juga ikut mengubah huruf matematika (_math mode_) supaya tetap serasi dengan huruf utama.

### _Times Roman atau Times New Roman_ --- `times`

### _TeX Gyre Termes_ --- `tex-gyre-termes`

### _XITS_ --- `xits`

### _Garamond_ --- `garamond`

### _Libertinus atau Libertine_ --- `libertinus`

### _Computer Modern Roman, Latin Modern Roman, atau Setel Manual_ --- `mainfont` _Tidak Digunakan_