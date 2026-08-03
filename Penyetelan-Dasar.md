Beberapa setelan dasar yang bisa Anda ubah melalui _documentclass_. 

> [!NOTE]
> Penyederhanaan setelan ini hanya ada untuk _template_ versi 2.

## Jenis Penomoran _Heading_ --- `heading`

### _Alphanumeric_

Penomoran yang paling biasa digunakan dalam karya tulisan di Indonesia. _Template_ ini juga memilih penomoran _heading alphanumeric_ sebagai bawaan.

<table>
<th>Biasa</th>
<th>Seperti Majalah</th>
<tr>
<td width="50%">

```latex
\documentclass[heading=alpha]{artikelmakalah}
```

<img alt="Alphanumeric" src="https://github.com/user-attachments/assets/a5c2d16d-c147-47eb-9f13-18ee6c8eba4a" />

</td>
<td width="50%">

```latex
\documentclass[heading=alpha-mag]{artikelmakalah}
```

<img alt="Alphanumeric Magazine" src="https://github.com/user-attachments/assets/113baa79-a9be-4aeb-9666-32892dc3d593" />

</td>
</tr>
</table>

### _Multilevel_

Penomoran terperinci yang umum digunakan pada dokumen besar. Nomornya dapat "berekor" sesuai posisi strukturnya.