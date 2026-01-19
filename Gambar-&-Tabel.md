# Menyisipkan Gambar ![graphicx](https://img.shields.io/badge/graphicx-package?style=flat-square&logo=hackthebox&logoColor=white&color=forestgreen)

Dalam _template_ ini, semua gambar diletakkan di dalam _folder_ `images`. Selain format gambar umum seperti `.jpg`, `.png`, atau lainnya, Anda juga dapat menyisipkan gambar berformat `.pdf` yang berasal dari hasil kompilasi LaTeX maupun _software_ pengolahan grafik data. Perintah yang digunakan untuk menyisipkan gambar adalah `\includegraphics`.

> **Perintah yang Mendasari Penyisipan Gambar**
> ```tex
> \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> ```
> 
> - Parameter `width` dapat diganti dengan `height` jika diperlukan.
> - Isilah `UKURAN_LEBAR_GAMBAR` dengan ukuran lebar gambar yang Anda inginkan (bisa memakai satuan pt, px, cm). Namun, lebar gambar lebih sering diisi dengan `.7\linewidth` (70%), `.6\linewidth` (60%), atau `.5\linewidth` (50%).
> - Isilah `LOKASI_FILE_GAMBAR` dengan _path_/jalur lokasi _file_ gambar yang Anda miliki.


## Sebaris dengan Teks (_Inline_)

Untuk menyisipkan gambar sebaris (seolah-olah gambarnya adalah bagian dari teks), gunakan perintah `\includegraphics` di posisi yang Anda inginkan.

> **Format**
> ```tex
> \includegraphics[width=UKURAN_LEBAR_GAMBAR]{LOKASI_FILE_GAMBAR}
> ```
> 
> - Parameter `width` dapat diganti dengan `height` jika diperlukan.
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
> - Parameter `width` dapat diganti dengan `height` jika diperlukan.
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
> - Parameter `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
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
> - Parameter `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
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

Untuk menyisipkan gambar di tengah dengan keterangan, gunakan perintah `\centering`, `\includegraphics`, dan `\caption` di dalam _environment_ `figure`.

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
> - Parameter `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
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
> - Parameter `width` dalam `\includegraphics` dapat diganti dengan `height` jika diperlukan.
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




# Membuat Tabel

## Tabel Konvensional `tabular`

### Sebaris dengan Teks (_Inline_)

### Di Tengah Tanpa Keterangan

### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

## Tabel Tabularray ![tabularray](https://img.shields.io/badge/tabularray-package?style=flat-square&logo=hackthebox&logoColor=black&color=gold)

### Tabel Semi-Konvensional `tblr`

#### Sebaris dengan Teks (_Inline_)

#### Di Tengah Tanpa Keterangan

#### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

#### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

### Tabel Standar `talltblr`

#### Di Tengah dengan Keterangan ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

#### Di Tengah dengan Keterangan dan Sumber ![float](https://img.shields.io/badge/float-package?style=flat-square&logo=hackthebox&logoColor=white&color=chocolate) ![caption](https://img.shields.io/badge/caption-package?style=flat-square&logo=hackthebox&logoColor=white&color=peru)

### Tabel Panjang `longtblr`

#### Dengan Keterangan

#### Dengan Keterangan dan Sumber