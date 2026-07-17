<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eac1c5e6-c48e-4ede-8ea9-68a8ed221a97" />
</picture>
Menyisipkan Gambar
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

<p align="center"><img src="https://img.shields.io/badge/graphicx-package?style=flat-square&logo=hackthebox&logoColor=white&color=forestgreen" /></p>

Dalam _template_ ini, semua gambar diletakkan di dalam _folder_ `images`. Selain format gambar umum seperti `.jpg`, `.png`, atau lainnya, Anda juga dapat menyisipkan gambar berformat `.pdf` yang berasal dari hasil kompilasi LaTeX maupun _software_ pengolahan grafik data. Perintah yang digunakan untuk menyisipkan gambar adalah `\includegraphics`.

> **Perintah yang Mendasari Penyisipan Gambar**
> ```tex
> \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> ```
> 
> - Setelan `width` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.


## Sebaris dengan Teks (_Inline_)

Untuk menyisipkan gambar sebaris (seolah-olah gambarnya adalah bagian dari teks), gunakan perintah `\includegraphics` di posisi yang Anda inginkan.

> **Format**
> ```tex
> \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> ```
> 
> - Setelan `width` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.

```tex
Setelah berhasil mengunduh katalog, saudara dapat mengeklik lambang \includegraphics[width=1cm]{image/Logo_Universitas_Terbuka.png} untuk kembali ke beranda situs Universitas Terbuka.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/41cf1d09-38b2-4246-8dc9-2b626fde5b41" />
</p>

## Di Tengah Tanpa Keterangan

Untuk menyisipkan gambar di tengah tanpa keterangan, bungkuslah perintah `\includegraphics` di dalam _environment_ `center`.

> **Format**
> ```tex
> \begin{center}
>     \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> \end{center}
> ```
> 
> - Setelan `width` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.

```tex
Lihatlah gambar di bawah ini.

\begin{center}
    \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
\end{center}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ff3f04e6-7c48-44ea-83ee-60e8c7b4fd54" />
</p>

## Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk menyisipkan gambar di tengah dengan keterangan, gunakan perintah `\centering`, `\includegraphics`, dan `\caption` di dalam _environment_ `figure`.

> **Format**
> ```tex
> \begin{figure}[H]
>     \centering
>     \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
> \end{figure}
> ```
> 
> - Setelan `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan gambar sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `fig:` seperti `fig:nama`.

> **Format untuk Keterangan Panjang**
> ```tex
> \begin{figure}[H]
>     \centering
>     \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
>     \longcaption{ISI_KETERANGAN \\ LANJUTAN_ISI_KETERANGAN \\ ...}
>     \label{KATA_TUNJUK}
> \end{figure}
> ```
> 
> - Setelan `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan gambar sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `fig:` seperti `fig:nama`.

```tex
Lihatlah \autoref{fig:rel-kereta}.

\begin{figure}[H]
    \centering
    \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
    \caption{Rel Kereta Api}
    \label{fig:rel-kereta}
\end{figure}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/0468dde2-66b4-4c2f-9330-8538f8d28a0c" />
</p>

```tex
Lihatlah \autoref{fig:rel-kereta}.

\begin{figure}[H]
    \centering
    \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
    \longcaption{Rel Kereta Api yang Diberi Kerikil sebagai Bantalan \\ untuk Meredam Getaran dari Kereta yang Melitas \\ di Atasnya}
    \label{fig:rel-kereta}
\end{figure}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8c067958-de9f-4e54-94bc-2faaff8d6b12" />
</p>

## Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk menyisipkan gambar di tengah dengan keterangan dan sumber, gunakan perintah `\centering`, `\includegraphics`, dan `\caption` di dalam _environment_ `figure`.

> **Format**
> ```tex
> \begin{figure}[H]
>     \centering
>     \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
>     \figuresource{SUMBER}
> \end{figure}
> ```
> 
> - Setelan `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan gambar sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `fig:` seperti `fig:nama`.
> - Isilah `SUMBER` dengan sumber perolehan gambar.

> **Format untuk Keterangan Panjang**
> ```tex
> \begin{figure}[H]
>     \centering
>     \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
>     \longcaption{ISI_KETERANGAN \\ LANJUTAN_ISI_KETERANGAN \\ ...}
>     \label{KATA_TUNJUK}
>     \figuresource{SUMBER}
> \end{figure}
> ```
> 
> - Setelan `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan gambar sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `fig:` seperti `fig:nama`.
> - Isilah `SUMBER` dengan sumber perolehan gambar.

```tex
Lihatlah \autoref{fig:rel-kereta}.

\begin{figure}[H]
    \centering
    \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
    \caption{Rel Kereta Api}
    \label{fig:rel-kereta}
    \figuresource{\url{https://railroads.dot.gov/railroad-safety/divisions/track/track}}
\end{figure}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/49662fcd-e5db-4614-adf1-6dc07deaeb3e" />
</p>

```tex
Lihatlah \autoref{fig:rel-kereta}.

\begin{figure}[H]
    \centering
    \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
    \longcaption{Rel Kereta Api yang Diberi Kerikil sebagai Bantalan \\ untuk Meredam Getaran dari Kereta yang Melitas \\ di Atasnya}
    \label{fig:rel-kereta}
    \figuresource{\url{https://railroads.dot.gov/railroad-safety/divisions/track/track}}
\end{figure}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/83b86761-c483-44f4-9867-0e114a34a464" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber gambar harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia gambar di dalam daftar pustaka, kemudian referensikan silang di dalam `\figuresource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Gambar dari Lembaga Transportasi Negara**
> ```tex
> @online{US-departement-transportation,
>     author = {{U.S. Departement of Transportation}},
>     title = {Track},
>     url = {https://railroads.dot.gov/railroad-safety/divisions/track/track}
> }
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{fig:rel-kereta}.
> 
> \begin{figure}[H]
>     \centering
>     \includegraphics[width=.7\linewidth]{image/Rail Track.jpeg}
>     \caption{Rel Kereta Api}
>     \label{fig:rel-kereta}
>     \figuresource{\citeauthor{US-departement-transportation}}
> \end{figure}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/f7b92291-33e3-4bbf-b664-7e7fc2fb6e90" />
> </p>





<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eac1c5e6-c48e-4ede-8ea9-68a8ed221a97" />
</picture>
Membuat Tabel
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

Pembuatan tabel di _LaTeX_ umumnya menggunakan format seperti ini.

> **Perintah yang Mendasari Pembuatan Tabel**
> ```tex
> \begin{ENVIRONMENT_TABEL}{SETELAN}
>     Kolom 1 Baris 1 & Kolom 2 Baris 1 & Kolom 3 Baris 1 & Kolom 4 Baris 1 & ... \\
>     Kolom 1 Baris 2 & Kolom 2 Baris 2 & Kolom 3 Baris 2 & Kolom 4 Baris 2 & ... \\
>     Kolom 1 Baris 3 & Kolom 2 Baris 3 & Kolom 3 Baris 3 & Kolom 4 Baris 3 & ... \\
>     Kolom 1 Baris 4 & Kolom 2 Baris 4 & Kolom 3 Baris 4 & Kolom 4 Baris 4 & ... \\
>     ... \\
> \end{ENVIRONMENT_TABEL}
> ```
> 
> - `ENVIRONMENT_TABEL` adalah nama _environment_ tabelnya, misalnya `tabular`
> - `SETELAN` adalah properti setelan untuk menyetel tabelnya
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru

Format di atas mungkin terlihat sulit bagi Anda yang baru memulai menulis dokumen LaTeX. Anda dapat menggunakan alat bantu [TablesGenerator](https://www.tablesgenerator.com/) untuk memudahkan proses pembuatan tabelnya.

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, jangan pernah mengubah/mengonversi tabel menjadi bentuk gambar!


## Tabel Konvensional `tabular`

`tabular` adalah tabel standar bawaan LaTeX, yang perlu ditangani dengan cara manual.

> **Format**
> ```tex
> \begin{tabular}{FORMAT_KOLOM}
>     Kolom 1 Baris 1 & Kolom 2 Baris 1 & Kolom 3 Baris 1 & Kolom 4 Baris 1 & ... \\
>     Kolom 1 Baris 2 & Kolom 2 Baris 2 & Kolom 3 Baris 2 & Kolom 4 Baris 2 & ... \\
>     Kolom 1 Baris 3 & Kolom 2 Baris 3 & Kolom 3 Baris 3 & Kolom 4 Baris 3 & ... \\
>     Kolom 1 Baris 4 & Kolom 2 Baris 4 & Kolom 3 Baris 4 & Kolom 4 Baris 4 & ... \\
>     ... \\
> \end{tabular}
> ```
> 
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

> **Format Tabel Umum Karya Tulis Ilmiah**
> 
> Hanya memiliki garis horizontal di bagian atas, bawah _header_, dan bagian terbawah.
> 
> ```tex
> \begin{tabular}{FORMAT_KOLOM}
>     \hline
>     Kolom 1 Baris 1 & Kolom 2 Baris 1 & Kolom 3 Baris 1 & Kolom 4 Baris 1 & ... \\
>     \hline
>     Kolom 1 Baris 2 & Kolom 2 Baris 2 & Kolom 3 Baris 2 & Kolom 4 Baris 2 & ... \\
>     Kolom 1 Baris 3 & Kolom 2 Baris 3 & Kolom 3 Baris 3 & Kolom 4 Baris 3 & ... \\
>     Kolom 1 Baris 4 & Kolom 2 Baris 4 & Kolom 3 Baris 4 & Kolom 4 Baris 4 & ... \\
>     ... \\
>     \hline
> \end{tabular}
> ```
> 
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

**Contoh Tabel**

```tex
\begin{tabular}{c l r}
    \hline
    No. & Provinsi & Jemaah Haji \\
    \hline
    1 & Jawa Barat & 39753 \\
    2 & Jawa Timur & 36980 \\
    3 & Jawa Tengah & 31757 \\
    4 & Banten & 10244 \\
    5 & Sumatera Utara & 8516 \\
    \hline
\end{tabular}
```

### Sebaris sebagai Pelurus Keterangan dan Isi Data

Tabel konvensional dapat digunakan untuk membuat daftar keterangan. 

**Format**

```tex
\begin{tabular}{@{}l@{\;}c@{\;}l@{}}
    ... &:& ... \\
    ...
\end{tabular}
```

```tex
Lihatlah keterangan di bawah ini.

\noindent \begin{tabular}{@{}l@{\;}c@{\;}l@{}}
     Nama Tempat &:& Gedung Serba Guna Tua \\
     Waktu &:& 15:00 -- Selesai \\
     Acara &:& Persekutuan Peneliti Muda
\end{tabular}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/5db2500b-87a8-4f63-9b0a-8a1f2dae9e14" />
</p>

### Di Tengah Tanpa Keterangan

Untuk membuat dan menyisipkan tabel di tengah tanpa keterangan, bungkuslah _environment_ `tabular` di dalam _environment_ `center`.

> **Format Tabel Umum Karya Ilmiah**
> ```tex
> \begin{center}
>     \begin{tabular}{FORMAT_KOLOM}
>         \hline
>         ... & ... \\
>         \hline
>         ... & ... \\
>         ... & ... \\
>         ... \\
>         \hline
>     \end{tabular}
> \end{center}
> ```
> 
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah tabel di bawah ini.

\begin{center}
    \begin{tabular}{c l r}
        \hline
        No. & Provinsi & Jemaah Haji \\
        \hline
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
        \hline
    \end{tabular}
\end{center}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/11f4ed1d-0e0f-4426-98b6-75c16a3e45d1" />
</p>


### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk membuat dan menyisipkan tabel di tengah dengan keterangan, gunakan perintah `\centering`, `\caption`, `\label`, dan _environment_ `tabular` di dalam _environment_ `table`.

> **Format Umum untuk Karya Ilmiah: Keterangan Pendek**
> ```tex
> \begin{table}[H]
>     \centering
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
>     \begin{tabular}{FORMAT_KOLOM}
>         \hline
>         ... & ... \\
>         \hline
>         ... & ... \\
>         ... & ... \\
>         ... \\
>         \hline
>     \end{tabular}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tabular`:
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

> **Format Umum untuk Karya Ilmiah: Keterangan Panjang**
> ```tex
> \begin{table}[H]
>     \centering
>     \longcaption{ISI_KETERANGAN \\ ISI_KETERANGAN_LANJUTAN \\ ...}
>     \label{KATA_TUNJUK}
>     \begin{tabular}{FORMAT_KOLOM}
>         \hline
>         ... & ... \\
>         \hline
>         ... & ... \\
>         ... & ... \\
>         ... \\
>         \hline
>     \end{tabular}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tabular`:
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji} ini.

\begin{table}[H]
    \centering
    \caption{Jemaah Haji Berdasarkan Provinsi}
    \label{table:BPS-jemaah-haji}
    \begin{tabular}{c l r}
        \hline
        No. & Provinsi & Jemaah Haji \\
        \hline
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
        \hline
    \end{tabular}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/79f93c53-157c-422c-b122-c428638cf12d" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \longcaption{Lima Provinsi dengan Jumlah \\ Jemaah Haji Terbanyak yang \\ Diberangkatkan ke Tanah Suci \\ Mekah (2024)}
    \label{table:BPS-jemaah-haji}
    \begin{tabular}{c l r}
        \hline
        No. & Provinsi & Jemaah Haji \\
        \hline
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
        \hline
    \end{tabular}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/245956b8-8b83-42af-8201-2cddd87d5102" />
</p>


### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk menyisipkan tabel di tengah dengan keterangan dan sumber, gunakan perintah `\centering`, `\caption`, `\label`, _environment_ `tabular`, dan perintah `\tablesource` di dalam _environment_ `table`.

> **Format Umum untuk Karya Ilmiah: Keterangan Singkat**
> ```tex
> \begin{table}[H]
>     \centering
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
>     \begin{tabular}{FORMAT_KOLOM}
>         \hline
>         ... & ... \\
>         \hline
>         ... & ... \\
>         ... & ... \\
>         ... \\
>         \hline
>     \end{tabular}
>     \tablesource{SUMBER}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tabular`:
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Isilah `SUMBER` dengan sumber perolehan tabel.

> **Format Umum untuk Karya Ilmiah: Keterangan Panjang**
> ```tex
> \begin{table}[H]
>     \centering
>     \longcaption{ISI_KETERANGAN \\ ISI_KETERANGAN_LANJUTAN \\ ...}
>     \label{KATA_TUNJUK}
>     \begin{tabular}{FORMAT_KOLOM}
>         \hline
>         ... & ... \\
>         \hline
>         ... & ... \\
>         ... & ... \\
>         ... \\
>         \hline
>     \end{tabular}
>     \tablesource{SUMBER}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tabular`:
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Isilah `SUMBER` dengan sumber perolehan tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \caption{Jemaah Haji Berdasarkan Provinsi}
    \label{table:BPS-jemaah-haji}
    \begin{tabular}{c l r}
        \hline
        No. & Provinsi & Jemaah Haji \\
        \hline
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
        \hline
    \end{tabular}
    \tablesource{\url{https://www.bps.go.id}}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/dd11e771-2056-44f8-88a4-9d342249b8e2" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \longcaption{Lima Provinsi dengan Jumlah \\ Jemaah Haji Terbanyak yang \\ Diberangkatkan ke Tanah Suci \\ Mekah (2024)}
    \label{table:BPS-jemaah-haji}
    \begin{tabular}{c l r}
        \hline
        No. & Provinsi & Jemaah Haji \\
        \hline
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
        \hline
    \end{tabular}
    \tablesource{\url{https://www.bps.go.id}}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/fade5252-57bc-43da-8533-eb8b42de051b" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber tabel harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia data tabelnya di dalam daftar pustaka, kemudian referensikan silang di dalam `\tablesource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Tabel dari Badan Pusat Statistik**
> ```tex
> @online{BPS-2025:jumlah-jemaah-24,
>     author = {{Badan Pusat Statistik Indonesia}},
>     year = 2025,
>     month = {Januari},
>     day = 14,
>     title = {Jumlah Jemaah Haji yang Diberangkatkan ke Tanah Suci {M}ekah Menurut Provinsi, 2024},
>     urldate = {Juli 31, 2025},
>     url = {https://www.bps.go.id/id/statistics-table/3/ZVZwMGQySkRRbWx6WnpSVmMyRkVTa052WlRoUGR6MDkjMyMwMDAw/jumlah-jemaah-haji-yang-diberangkatkan-ke-tanah-suci-mekah-menurut-provinsi.html?year=2024}
> } 
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{table:BPS-jemaah-haji}.
> 
> \begin{table}[H]
>     \centering
>     \caption{Jemaah Haji Berdasarkan Provinsi}
>     \label{table:BPS-jemaah-haji}
>     \begin{tabular}{c l r}
>         \hline
>         No. & Provinsi & Jemaah Haji \\
>         \hline
>         1 & Jawa Barat & 39753 \\
>         2 & Jawa Timur & 36980 \\
>         3 & Jawa Tengah & 31757 \\
>         4 & Banten & 10244 \\
>         5 & Sumatera Utara & 8516 \\
>         \hline
>     \end{tabular}
>     \tablesource{\citeA{BPS-2025:jumlah-jemaah-24}}
> \end{table}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/ce9e5e4c-830f-49d5-a560-c6b1f7469830" />
> </p>


## Tabel Tabularray ![tabularray](https://img.shields.io/badge/tabularray-package?style=flat-square&logo=hackthebox&logoColor=black&color=gold)

Tabel `tabularray` adalah revolusi dalam pembuatan tabel di LaTeX yang dapat memisahkan pemformatan dan isi tabel. Tabel ini dapat dikustomisasi dengan mudah, serta mendukung pembungkusan teks otomatis dan penggabungan sel (_merge_) yang jauh lebih manusiawi.

### Tabel Semi-Konvensional `tblr`

`tblr` dapat dikatakan sebagai tabel semi-konvensional karena memiliki dukungan kustomisasi yang lebih manusiawi, tapi masih perlu diperlakukan seperti tabel konvensional `tabular`.

> **Format**
> ```tex
> \begin{tblr}{colspec={FORMAT_KOLOM}, SETELAN_LAINNYA}
>     Kolom 1 Baris 1 & Kolom 2 Baris 1 & Kolom 3 Baris 1 & Kolom 4 Baris 1 & ... \\
>     Kolom 1 Baris 2 & Kolom 2 Baris 2 & Kolom 3 Baris 2 & Kolom 4 Baris 2 & ... \\
>     Kolom 1 Baris 3 & Kolom 2 Baris 3 & Kolom 3 Baris 3 & Kolom 4 Baris 3 & ... \\
>     Kolom 1 Baris 4 & Kolom 2 Baris 4 & Kolom 3 Baris 4 & Kolom 4 Baris 4 & ... \\
>     ... \\
> \end{tblr}
> ```
> 
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

> **Format Tabel Umum Karya Tulis Ilmiah**
> ```tex
> \begin{tblr}{
>         colspec={FORMAT_KOLOM},
>         hline{1,2,Z}={solid}
>     }
>     Kolom 1 Baris 1 & Kolom 2 Baris 1 & Kolom 3 Baris 1 & Kolom 4 Baris 1 & ... \\
>     Kolom 1 Baris 2 & Kolom 2 Baris 2 & Kolom 3 Baris 2 & Kolom 4 Baris 2 & ... \\
>     Kolom 1 Baris 3 & Kolom 2 Baris 3 & Kolom 3 Baris 3 & Kolom 4 Baris 3 & ... \\
>     Kolom 1 Baris 4 & Kolom 2 Baris 4 & Kolom 3 Baris 4 & Kolom 4 Baris 4 & ... \\
>     ... \\
> \end{tblr}
> ```
> 
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel


#### Di Tengah Tanpa Keterangan

Untuk membuat dan menyisipkan tabel di tengah tanpa keterangan, bungkuslah _environment_ `tblr` di dalam _environment_ `center`.

> **Format Umum untuk Karya Tulis Ilmiah**
> ```tex
> \begin{center}
>     \begin{tblr}{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid}
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{tblr}
> \end{center}
> ```
> 
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah tabel di bawah ini.

\begin{center}
    \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
    \end{tblr}
\end{center}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/d7aa262b-0bc5-4cb3-a40e-e96a96d1eb20" />
</p>

#### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk membuat dan menyisipkan tabel di tengah dengan keterangan, gunakan perintah `\centering`, `\caption`, `\label`, dan _environment_ `tblr` di dalam _environment_ `table`.

> **Format Umum untuk Karya Tulis Ilmiah: Keterangan Singkat**
> ```tex
> \begin{table}[H]
>     \centering
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
>     \begin{tblr}{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid}
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{tblr}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

> **Format Umum untuk Karya Tulis Ilmiah: Keterangan Panjang**
> ```tex
> \begin{table}[H]
>     \centering
>     \longcaption{ISI_KETERANGAN \\ ISI_KETERANGAN_LANJUTAN \\ ...}
>     \label{KATA_TUNJUK}
>     \begin{tblr}{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid}
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{tblr}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \caption{Jemaah Haji Berdasarkan Provinsi}
    \label{table:BPS-jemaah-haji}
    \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
    \end{tblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/f54bdf42-55b3-4bf2-b341-4928255b8637" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \longcaption{Lima Provinsi dengan Jumlah \\ Jemaah Haji Terbanyak yang \\ Diberangkatkan ke Tanah Suci \\ Mekah (2024)}
    \label{table:BPS-jemaah-haji}
    \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
    \end{tblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/c456c685-6276-4abd-bb19-488969c8d94c" />
</p>


#### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

Untuk membuat dan menyisipkan tabel di tengah dengan keterangan dan sumber, gunakan perintah `\centering`, `\caption`, `\label`, _environment_ `tblr`, dan perintah `\tablesource` di dalam _environment_ `table`.

> **Format Umum untuk Karya Tulis Ilmiah: Keterangan Singkat**
> ```tex
> \begin{table}[H]
>     \centering
>     \caption{ISI_KETERANGAN}
>     \label{KATA_TUNJUK}
>     \begin{tblr}{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid}
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{tblr}
>     \tablesource{SUMBER}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> - Isilah `SUMBER` dengan sumber perolehan tabel.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

> **Format Umum untuk Karya Tulis Ilmiah: Keterangan Panjang**
> ```tex
> \begin{table}[H]
>     \centering
>     \longcaption{ISI_KETERANGAN \\ ISI_KETERANGAN_LANJUTAN \\ ...}
>     \label{KATA_TUNJUK}
>     \begin{tblr}{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid}
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{tblr}
>     \tablesource{SUMBER}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> - Isilah `SUMBER` dengan sumber perolehan tabel.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \caption{Jemaah Haji Berdasarkan Provinsi}
    \label{table:BPS-jemaah-haji}
    \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
    \end{tblr}
    \tablesource{\url{https://www.bps.go.id}}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/7b21b38c-2486-42a4-ae48-1b847168afd3" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \longcaption{Lima Provinsi dengan Jumlah \\ Jemaah Haji Terbanyak yang \\ Diberangkatkan ke Tanah Suci \\ Mekah (2024)}
    \label{table:BPS-jemaah-haji}
    \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Jawa Barat & 39753 \\
        2 & Jawa Timur & 36980 \\
        3 & Jawa Tengah & 31757 \\
        4 & Banten & 10244 \\
        5 & Sumatera Utara & 8516 \\
    \end{tblr}
    \tablesource{\url{https://www.bps.go.id}}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8a25d0cf-bbe5-44a5-8bc2-5dcc8205a399" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber tabel harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia data tabelnya di dalam daftar pustaka, kemudian referensikan silang di dalam `\tablesource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Tabel dari Badan Pusat Statistik**
> ```tex
> @online{BPS-2025:jumlah-jemaah-24,
>     author = {{Badan Pusat Statistik Indonesia}},
>     year = 2025,
>     month = {Januari},
>     day = 14,
>     title = {Jumlah Jemaah Haji yang Diberangkatkan ke Tanah Suci {M}ekah Menurut Provinsi, 2024},
>     urldate = {Juli 31, 2025},
>     url = {https://www.bps.go.id/id/statistics-table/3/ZVZwMGQySkRRbWx6WnpSVmMyRkVTa052WlRoUGR6MDkjMyMwMDAw/jumlah-jemaah-haji-yang-diberangkatkan-ke-tanah-suci-mekah-menurut-provinsi.html?year=2024}
> } 
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{table:BPS-jemaah-haji}.
> 
> \begin{table}[H]
>     \centering
>     \caption{Jemaah Haji Berdasarkan Provinsi}
>     \label{table:BPS-jemaah-haji}
>     \begin{tblr}{colspec={c l r}, hline{1,2,Z}={solid}}
>         No. & Provinsi & Jemaah Haji \\
>         1 & Jawa Barat & 39753 \\
>         2 & Jawa Timur & 36980 \\
>         3 & Jawa Tengah & 31757 \\
>         4 & Banten & 10244 \\
>         5 & Sumatera Utara & 8516 \\
>     \end{tblr}
>     \tablesource{\citeNP{BPS-2025:jumlah-jemaah-24}}
> \end{table}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/363f0dbe-b4b4-4bc7-87d2-9b7c89569b68" />
> </p>


### Tabel Standar `talltblr`

`talltblr` merupakan tabel yang memiliki keterangan, label, dan _footnote_ secara tersendiri. Pada tabel jenis ini, Anda tidak perlu menggunakan `\caption`, `\label`, dan `\tablesource`.

#### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

> **Format Umum untuk Karya Tulis Ilmiah**
> ```tex
> \begin{table}[H]
>     \centering
>     \begin{talltblr}[
>             caption={ISI_KETERANGAN},
>             label={KATA_TUNJUK},
>             ...
>         ]{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid},
>             ...
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{talltblr}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \begin{talltblr}[
        caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
        label={table:BPS-jemaah-haji}
    ]{colspec={c l l}, hline{1-2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Aceh & 4593 \\
        2 & Bali & 725 \\
        3 & Banten & 10244 \\
        4 & Bengkulu & 1685 \\
        5 & DI Yogyakarta & 3306 \\
        6 & DKI Jakarta & 7885 \\
        7 & Gorontalo & 999 \\
        8 & Jambi & 3051 \\
        9 & Jawa Barat & 39753 \\
        10 & Jawa Tengah & 31757 \\
    \end{talltblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/6146f940-dcd8-48ad-ad60-19b04ee9fe43" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \begin{talltblr}[
        caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
        label={table:BPS-jemaah-haji},
        note{b}={Jumlah jemaah haji terbanyak}
    ]{colspec={c l l}, hline{1-2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Aceh & 4593 \\
        2 & Bali & 725 \\
        3 & Banten & 10244 \\
        4 & Bengkulu & 1685 \\
        5 & DI Yogyakarta & 3306 \\
        6 & DKI Jakarta & 7885 \\
        7 & Gorontalo & 999 \\
        8 & Jambi & 3051 \\
        9 & Jawa Barat & 39753\TblrNote{b} \\
        10 & Jawa Tengah & 31757 \\
    \end{talltblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/cc4b1bff-4923-437f-b383-6eabf2e82d17" />
</p>


#### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

> **Format Umum untuk Karya Tulis Ilmiah**
> ```tex
> \begin{table}[H]
>     \centering
>     \begin{talltblr}[
>             caption={ISI_KETERANGAN},
>             label={KATA_TUNJUK},
>             remark{Sumber}={SUMBER},
>             ...
>         ]{
>             colspec={FORMAT_KOLOM},
>             hline{1,2,Z}={solid},
>             ...
>         }
>         ... & ... \\
>         ... & ... \\
>         ... \\
>     \end{talltblr}
> \end{table}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> - Isilah `SUMBER` dengan sumber perolehan tabel.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \begin{talltblr}[
        caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
        label={table:BPS-jemaah-haji},
        remark{Sumber}={\url{https://www.bps.go.id}}
    ]{colspec={c l l}, hline{1-2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Aceh & 4593 \\
        2 & Bali & 725 \\
        3 & Banten & 10244 \\
        4 & Bengkulu & 1685 \\
        5 & DI Yogyakarta & 3306 \\
        6 & DKI Jakarta & 7885 \\
        7 & Gorontalo & 999 \\
        8 & Jambi & 3051 \\
        9 & Jawa Barat & 39753 \\
        10 & Jawa Tengah & 31757 \\
    \end{talltblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ea6c74ca-e8c0-4cba-82ce-c51df61bddaa" />
</p>

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{table}[H]
    \centering
    \begin{talltblr}[
        caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
        label={table:BPS-jemaah-haji},
        remark{Sumber}={\url{https://www.bps.go.id}},
        note{b}={Jumlah jemaah haji terbanyak}
    ]{colspec={c l l}, hline{1-2,Z}={solid}}
        No. & Provinsi & Jemaah Haji \\
        1 & Aceh & 4593 \\
        2 & Bali & 725 \\
        3 & Banten & 10244 \\
        4 & Bengkulu & 1685 \\
        5 & DI Yogyakarta & 3306 \\
        6 & DKI Jakarta & 7885 \\
        7 & Gorontalo & 999 \\
        8 & Jambi & 3051 \\
        9 & Jawa Barat & 39753\TblrNote{b} \\
        10 & Jawa Tengah & 31757 \\
    \end{talltblr}
\end{table}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/2896bc60-a2a5-45aa-9fdb-d667dbe0ecca" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber tabel harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia data tabelnya di dalam daftar pustaka, kemudian referensikan silang di dalam `\tablesource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Tabel dari Badan Pusat Statistik**
> ```tex
> @online{BPS-2025:jumlah-jemaah-24,
>     author = {{Badan Pusat Statistik Indonesia}},
>     year = 2025,
>     month = {Januari},
>     day = 14,
>     title = {Jumlah Jemaah Haji yang Diberangkatkan ke Tanah Suci {M}ekah Menurut Provinsi, 2024},
>     urldate = {Juli 31, 2025},
>     url = {https://www.bps.go.id/id/statistics-table/3/ZVZwMGQySkRRbWx6WnpSVmMyRkVTa052WlRoUGR6MDkjMyMwMDAw/jumlah-jemaah-haji-yang-diberangkatkan-ke-tanah-suci-mekah-menurut-provinsi.html?year=2024}
> } 
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{table:BPS-jemaah-haji}.
> 
> \begin{table}[H]
>     \centering
>     \begin{talltblr}[
>         caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
>         label={table:BPS-jemaah-haji},
>         remark{Sumber}={\citeNP{BPS-2025:jumlah-jemaah-24}}
>     ]{colspec={c l l}, hline{1-2,Z}={solid}}
>         No. & Provinsi & Jemaah Haji \\
>         1 & Aceh & 4593 \\
>         2 & Bali & 725 \\
>         3 & Banten & 10244 \\
>         4 & Bengkulu & 1685 \\
>         5 & DI Yogyakarta & 3306 \\
>         6 & DKI Jakarta & 7885 \\
>         7 & Gorontalo & 999 \\
>         8 & Jambi & 3051 \\
>         9 & Jawa Barat & 39753 \\
>         10 & Jawa Tengah & 31757 \\
>     \end{talltblr}
> \end{table}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/45773a62-2a31-4407-a5e2-22aa7059d150" />
> </p>

### Tabel Panjang `longtblr`

`longtblr` merupakan tabel yang memiliki keterangan, label, dan _footnote_ secara mandiri. Umumnya `longtblr` digunakan untuk tabel dengan data yang sangat banyak hingga perlu lebih dari satu halaman. Pada tabel jenis ini, Anda tidak memerlukan perintah `\caption`, `\label`, `\tablesource`, dan _environment_ `table`.

#### Dengan Keterangan

> **Format Umum untuk Karya Tulis Ilmiah**
> ```tex
> \begin{longtblr}[
>         caption={ISI_KETERANGAN},
>         label={KATA_TUNJUK},
>         ...
>     ]{
>         colspec={FORMAT_KOLOM},
>         hline{1,2,Z}={solid},
>         rowhead=1,
>         ...
>     }
>     ... & ... \\
>     ... & ... \\
>     ... \\
> \end{longtblr}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `rowhead` adalah baris _header_. Pada contoh `rowhead=1`, ini artinya baris 1 akan menjadi _header_ yang muncul berulang-ulang setiap pemotongan tabel ke halaman baru.
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{longtblr}[
    caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
    label={table:BPS-jemaah-haji},
    note{b}={Jumlah jemaah haji terbanyak}
]{colspec={c l l}, hline{1-2,Z}={solid}, rowhead=1}
    No. & Provinsi & Jemaah Haji \\
    1 & Aceh & 4593 \\
    2 & Bali & 725 \\
    3 & Banten & 10244 \\
    4 & Bengkulu & 1685 \\
    5 & DI Yogyakarta & 3306 \\
    6 & DKI Jakarta & 7885 \\
    7 & Gorontalo & 999 \\
    8 & Jambi & 3051 \\
    9 & Jawa Barat & 39753\TblrNote{b} \\
    10 & Jawa Tengah & 31757 \\
    11 & Jawa Timur & 36980 \\
    12 & Kalimantan Barat & 2588 \\
    13 & Kalimantan Selatan & 4040 \\
    14 & Kalimantan Tengah & 1672 \\
    15 & Kalimantan Timur & 2716 \\
    16 & Kalimantan Utara & 436 \\
    17 & Kepulauan Bangka Belitung & 1098 \\
    18 & Kepulauan Riau & 1305 \\
    19 & Lampung & 7152 \\
    20 & Maluku & 1080 \\
    21 & Maluku Utara & 1102 \\
    22 & Nusa Tenggara Barat & 4750 \\
    23 & Nusa Tenggara Timur & 689 \\
    24 & Papua & 1070 \\
    25 & Papua Barat & 739 \\
    26 & Riau & 5252 \\
    27 & Sulawesi Barat & 1508 \\
    28 & Sulawesi Selatan & 7758 \\
    29 & Sulawesi Tengah & 2055 \\
    30 & Sulawesi Tenggara & 2098 \\
    31 & Sulawesi Utara & 711 \\
    32 & Sumatera Barat & 4780 \\
    33 & Sumatera Selatan & 7205 \\
    34 & Sumatera Utara & 8516 \\
       & Indonesia & 211298 
\end{longtblr}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ee8e3a63-d9a0-4029-b404-4b72a2bd9207" />
<img width="70%" src="https://github.com/user-attachments/assets/7ef93104-de6e-4c26-9a89-1d59f96fbe3e" />
</p>

#### Dengan Keterangan dan Sumber

> **Format Umum untuk Karya Tulis Ilmiah**
> ```tex
> \begin{longtblr}[
>         caption={ISI_KETERANGAN},
>         label={KATA_TUNJUK},
>         remark{Sumber}={SUMBER},
>         ...
>     ]{
>         colspec={FORMAT_KOLOM},
>         hline{1,2,Z}={solid},
>         rowhead=1,
>         ...
>     }
>     ... & ... \\
>     ... & ... \\
>     ... \\
> \end{longtblr}
> ```
> 
> Dalam `table`:
> - Isilah `ISI_KETERANGAN` dengan keterangan yang sesuai dengan tabel sisipan Anda.
> - Isilah `KATA_TUNJUK` dengan nama sebutan untuk referensi silang, biasanya diawali dengan `table:` seperti `table:nama`.
> - Isilah `SUMBER` dengan sumber perolehan tabel.
> 
> Dalam `tblr`:
> - `FORMAT_KOLOM` adalah format kolom tabelnya
>   - `l` _Left aligned_
>   - `c` _Center_
>   - `r` _Right aligned_
>   - `X` _Expandable_. Dapat melebar sendiri, _word-wrap_, serta memiliki argumen tambahan dengan `X[..., ..., ...]`, seperti:
>     - `X[l]` _Expandable, left aligned_
>     - `X[c]` _Expandable, center_
>     - `X[r]` _Expandable, right aligned_
>     - `X[j]` _Expandable, justified_
>     - `X[5cm]` _Berlebar 5cm_
> - `rowhead` adalah baris _header_. Pada contoh `rowhead=1`, ini artinya baris 1 akan menjadi _header_ yang muncul berulang-ulang setiap pemotongan tabel ke halaman baru.
> - `SETELAN_LAIN` dapat diisi dengan beberapa setelan tabel tabularray
> - Gunakan `&` untuk membuat kolom baru
> - Gunakan `\\` untuk membuat baris baru
> - Gunakan `\hline` di dalam isian untuk membuat garis horizontal di tabel
> - Gunakan `|` di dalam `FORMAT_KOLOM` untuk membuat garis vertikal di tabel

```tex
Lihatlah \autoref{table:BPS-jemaah-haji}.

\begin{longtblr}[
    caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
    label={table:BPS-jemaah-haji},
    remark{Sumber}={\url{https://www.bps.go.id}},
    note{b}={Jumlah jemaah haji terbanyak}
]{colspec={c l l}, hline{1-2,Z}={solid}, rowhead=1}
    No. & Provinsi & Jemaah Haji \\
    1 & Aceh & 4593 \\
    2 & Bali & 725 \\
    3 & Banten & 10244 \\
    4 & Bengkulu & 1685 \\
    5 & DI Yogyakarta & 3306 \\
    6 & DKI Jakarta & 7885 \\
    7 & Gorontalo & 999 \\
    8 & Jambi & 3051 \\
    9 & Jawa Barat & 39753\TblrNote{b} \\
    10 & Jawa Tengah & 31757 \\
    11 & Jawa Timur & 36980 \\
    12 & Kalimantan Barat & 2588 \\
    13 & Kalimantan Selatan & 4040 \\
    14 & Kalimantan Tengah & 1672 \\
    15 & Kalimantan Timur & 2716 \\
    16 & Kalimantan Utara & 436 \\
    17 & Kepulauan Bangka Belitung & 1098 \\
    18 & Kepulauan Riau & 1305 \\
    19 & Lampung & 7152 \\
    20 & Maluku & 1080 \\
    21 & Maluku Utara & 1102 \\
    22 & Nusa Tenggara Barat & 4750 \\
    23 & Nusa Tenggara Timur & 689 \\
    24 & Papua & 1070 \\
    25 & Papua Barat & 739 \\
    26 & Riau & 5252 \\
    27 & Sulawesi Barat & 1508 \\
    28 & Sulawesi Selatan & 7758 \\
    29 & Sulawesi Tengah & 2055 \\
    30 & Sulawesi Tenggara & 2098 \\
    31 & Sulawesi Utara & 711 \\
    32 & Sumatera Barat & 4780 \\
    33 & Sumatera Selatan & 7205 \\
    34 & Sumatera Utara & 8516 \\
       & Indonesia & 211298 
\end{longtblr}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/b318a83f-662f-40fc-801b-7792ab278715" />
<img width="70%" src="https://github.com/user-attachments/assets/1bc31096-e196-4557-9d6d-14c26acf97f5" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber tabel harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia data tabelnya di dalam daftar pustaka, kemudian referensikan silang di dalam `\tablesource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Tabel dari Badan Pusat Statistik**
> ```tex
> @online{BPS-2025:jumlah-jemaah-24,
>     author = {{Badan Pusat Statistik Indonesia}},
>     year = 2025,
>     month = {Januari},
>     day = 14,
>     title = {Jumlah Jemaah Haji yang Diberangkatkan ke Tanah Suci {M}ekah Menurut Provinsi, 2024},
>     urldate = {Juli 31, 2025},
>     url = {https://www.bps.go.id/id/statistics-table/3/ZVZwMGQySkRRbWx6WnpSVmMyRkVTa052WlRoUGR6MDkjMyMwMDAw/jumlah-jemaah-haji-yang-diberangkatkan-ke-tanah-suci-mekah-menurut-provinsi.html?year=2024}
> } 
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{table:BPS-jemaah-haji}.
> 
> \begin{longtblr}[
>     caption={Sepuluh Provinsi dengan Jumlah Jemaah Haji Terbanyak yang Diberangkatkan ke Tanah Suci Mekah (2024)},
>     label={table:BPS-jemaah-haji},
>     remark{Sumber}={\citeNP{BPS-2025:jumlah-jemaah-24}}
> ]{colspec={c l l}, hline{1-2,Z}={solid}, rowhead=1}
>     No. & Provinsi & Jemaah Haji \\
>     1 & Aceh & 4593 \\
>     2 & Bali & 725 \\
>     3 & Banten & 10244 \\
>     4 & Bengkulu & 1685 \\
>     5 & DI Yogyakarta & 3306 \\
>     6 & DKI Jakarta & 7885 \\
>     7 & Gorontalo & 999 \\
>     8 & Jambi & 3051 \\
>     9 & Jawa Barat & 39753 \\
>     10 & Jawa Tengah & 31757 \\
>     11 & Jawa Timur & 36980 \\
>     12 & Kalimantan Barat & 2588 \\
>     13 & Kalimantan Selatan & 4040 \\
>     14 & Kalimantan Tengah & 1672 \\
>     15 & Kalimantan Timur & 2716 \\
>     16 & Kalimantan Utara & 436 \\
>     17 & Kepulauan Bangka Belitung & 1098 \\
>     18 & Kepulauan Riau & 1305 \\
>     19 & Lampung & 7152 \\
>     20 & Maluku & 1080 \\
>     21 & Maluku Utara & 1102 \\
>     22 & Nusa Tenggara Barat & 4750 \\
>     23 & Nusa Tenggara Timur & 689 \\
>     24 & Papua & 1070 \\
>     25 & Papua Barat & 739 \\
>     26 & Riau & 5252 \\
>     27 & Sulawesi Barat & 1508 \\
>     28 & Sulawesi Selatan & 7758 \\
>     29 & Sulawesi Tengah & 2055 \\
>     30 & Sulawesi Tenggara & 2098 \\
>     31 & Sulawesi Utara & 711 \\
>     32 & Sumatera Barat & 4780 \\
>     33 & Sumatera Selatan & 7205 \\
>     34 & Sumatera Utara & 8516 \\
>     & Indonesia & 211298 
> \end{longtblr}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/3301c41c-ba30-45e2-ac90-16c0d35c9517" />
> <img width="70%" src="https://github.com/user-attachments/assets/32e7515d-5a92-4a17-a5b8-6fc57a60ffbc" />
> </p>