Beberapa setelan dasar yang bisa Anda ubah melalui _documentclass_. 

> [!NOTE]
> Penyederhanaan setelan ini hanya ada untuk _template_ versi 2.

## Jenis Penomoran _Heading_ --- `heading`

Semua jenis _template_ menggunakan penomoran _heading Alphanumeric_ `alpha`. Setelan yang digunakan saat `heading` tidak disetel atau dikosongkan dari _documentclass_ adalah _Alphanumeric_ biasa (`alpha`).

### _Alphanumeric_

Penomoran kombinasi huruf, Romawi, dan angka Arab yang paling biasa digunakan dalam karya tulisan di Indonesia. _Template_ ini juga memilih penomoran _heading alphanumeric_ sebagai bawaan.

Ada versi biasa dan majalah. Versi majalah (`mag`) akan menggunakan ukuran huruf paling besar pada tingkat _heading_ pertama (Bab di makalah dan Seksi/Bagian di artikel).

<table>
<th>Biasa (<code>alpha</code>)</th>
<th>Seperti Majalah (<code>alpha-mag</code>)</th>
<tr>
<td width="50%">

**Cara Pakai**

```latex
heading=alpha
```

**Contoh Penyetelan**

```latex
\documentclass[heading=alpha, mainfont=times]{artikelmakalah}
```

<img alt="Alphanumeric" src="https://github.com/user-attachments/assets/a5c2d16d-c147-47eb-9f13-18ee6c8eba4a" />

</td>
<td width="50%">

**Cara Pakai**

```latex
heading=alpha-mag
```

**Contoh Penyetelan**

```latex
\documentclass[heading=alpha-mag, mainfont=times]{artikelmakalah}
```

<img alt="Alphanumeric Magazine" src="https://github.com/user-attachments/assets/113baa79-a9be-4aeb-9666-32892dc3d593" />

</td>
</tr>
</table>

### _Multilevel_

Penomoran terperinci yang umum digunakan pada dokumen besar. Nomornya dapat "berekor" sesuai posisi strukturnya.

Terdapat versi biasa dan majalah. Versi majalah (`mag`) akan menggunakan ukuran huruf paling besar pada tingkat _heading_ pertama (Bab di makalah dan Seksi/Bagian di artikel).

<table>
<th>Biasa (<code>multi</code>)</th>
<th>Seperti Majalah (<code>multi-mag</code>)</th>
<tr>
<td width="50%">

**Cara Pakai**

```latex
heading=multi
```

**Contoh Penyetelan**

```latex
\documentclass[heading=multi, mainfont=times]{artikelmakalah}
```

<img alt="Multilevel" src="https://github.com/user-attachments/assets/4dcf27c3-b2d6-4b42-8bb2-a2c613bf1db3" />

</td>
<td width="50%">

**Cara Pakai**

```latex
heading=multi-mag
```

**Contoh Penyetelan**

```latex
\documentclass[heading=multi-mag, mainfont=times]{artikelmakalah}
```

<img alt="Multilevel Magazine" src="https://github.com/user-attachments/assets/f7ebf5c7-c03f-4c61-972a-b2fb0dd2a4ef" />

</td>
</tr>
</table>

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
<img width="50%" alt="APA Like" src="https://github.com/user-attachments/assets/c944703f-fb20-41cb-992a-c2a6717d0dc4" />
</p>
