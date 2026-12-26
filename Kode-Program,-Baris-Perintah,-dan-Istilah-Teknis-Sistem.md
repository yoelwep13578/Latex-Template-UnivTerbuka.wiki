> [!IMPORTANT]
> Perubahan di _template_ versi 2:
> - Perintah `\verbinlinesnippet{}` dihapus karena tidak stabil. Gunakan `\inlinesnippet{}` sebagai gantinya.
> - Sisipan blok kode program yang berintegrasi dengan `tcolorbox`. Dapat digunakan dengan _environment_:
>   - `lstcode` untuk blok kode tanpa keterangan
>   - `lstcodecap` untuk blok kode yang disertai keterangan
> - Style kode bernomor
>   - `[style=numbered]` hanya untuk _environment_ `lstlisting`
>   - `[style=lstcodenumbered]` hanya untuk _environment_ `lstcode` dan `lstcodecap`

# Istilah Sistem, Baris Perintah, dan Kode Sebaris

## Teks _Monospace_ Polos (`\texttt{}`)

Perintah `\texttt` digunakan untuk menulis istilah sistem atau baris perintah yang ramah untuk dilihat & disalin.

**Contoh**

```tex
Sistem operasi Linux berbasis/berturunan dari Debian umumnya menggunakan \texttt{apt} 
sebagai pengelola paket aplikasinya. Dalam \texttt{apt}, daftar repositori kumpulan 
aplikasi tersimpan di \texttt{/etc/apt/sources.list}. Rutinitas yang perlu dilakukan 
setelah beres menginstal sistem operasi ini adalah memperbarui daftar kesediaan 
aplikasi dengan menjalankan perintah \texttt{sudo apt update}, kemudian memperbarui 
semua aplikasi ke versi yang lebih baru dengan perintah \texttt{sudo apt upgrade}. 
Perhatikan bahwa di sini kita tidak lagi memakai \texttt{apt-get} karena perintah itu 
sudah ketinggalan zaman.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/44f7cc56-742c-4962-a7ca-0996b43f45c2" />
</p>

> [!NOTE]
> Perintah `\texttt` hanya mengubah _font_-nya menjadi _monospace_, tetapi tidak mengisolasi karakter yang memicu bentrok dengan bahasa kode LaTeX. Cara lain untuk menyisipkan istilah sistem atau baris perintah yang ramah untuk dilihat & disalin adalah dengan menggunakan perintah `\verb`.

## Teks _Monospace_ yang Aman dengan Karakter Kode LaTeX (`\verb`)

Perintah \verb (_verbatim_) dipakai untuk menuliskan karakter khusus (seperti #, %, \, ~) tanpa perlu meng-_escape character_ (seperti `\#`, `\%`, `\textbackslash`, `\textasciitilde`). Namun, kekurangannya adalah tidak mendukung pemutusan baris (_no word-wrap_). Jika perintah yang Anda tulis terlalu panjang hingga melewati batas margin, teks tersebut akan terus memanjang ke samping keluar dari kertas.

> **Format `\verb`**
> ```tex
> \verb| ... |
> ```
> Simbol `|` digunakan sebagai _delimiter_. Jika _delimiter_ ini bentrok dengan kode Anda, Anda dapat menggantinya dengan karakter lain (kanan kiri harus sama).

**Contoh**

```tex
Untuk mengamankan \textit{server}, Anda bisa mengatur hak akses pada berkas konfigurasi 
kunci dengan perintah \verb|chmod 600 ~/.ssh/id_rsa|. Selain itu, periksa juga apakah 
layanan SSH sudah berjalan dengan memantau log pada berkas \verb|/var/log/auth.log|. 
Perhatikan bahwa perintah \verb|systemctl status ssh| harus memberikan hasil berupa 
\verb|active (running)| agar koneksi jarak jauh dapat dilakukan.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8eab6a80-f368-4b7a-b079-cd34f68e1bc0" />
</p>

## Teks _Monospace_ yang Aman dengan Karakter Kode LaTeX dan Bisa Memutus Kata (`\lstinline`) ![listings](https://img.shields.io/badge/listings-package?style=flat-square&logo=hackthebox&logoColor=white&color=darkslatewhite)

Jika kurang suka dengan kelemahan perintah _inline verbatim_ di atas, Anda bisa menggunakan perintah `\lstinline` untuk menuliskan perintah _terminal_ atau baris kode yang sangat panjang. Teks yang sudah panjang mencapai margin kanan akan di-_wrap_/diputus supaya dokumen tetap terlihat rapi.

> **Format `\lstinline` dengan _Delimiter_**
> ```tex
> \lstinline| ... |
> ```
> Simbol `|` digunakan sebagai _delimiter_. Jika _delimiter_ ini bentrok dengan kode Anda, Anda dapat menggantinya dengan karakter lain (kanan kiri harus sama).

> **Format `\lstinline` Lain**
> ```tex
> \lstinline{...}
> ```

**Contoh**

```tex
Dalam pengelolaan Docker, terkadang kita perlu membersihkan semua sumber daya yang 
tidak terpakai (seperti kontainer yang berhenti, jaringan yang tidak digunakan, dan 
cache pembuatan citra) dengan menjalankan perintah yang cukup panjang yaitu 
\lstinline|docker system prune --all --force --volumes|. Jika Anda ingin melihat 
penggunaan penyimpanan secara detail per kontainer, Anda bisa menggunakan perintah 
\lstinline|docker container ls --size --format "table {{.ID}}\t{{.Names}}\t{{.Size}}"|
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ba927048-3986-4230-87ff-a5b31d3f73fb" />
</p>

## Teks _Monospace_ Berbungkus Kotak Seperti _Markdown_ (`\inlinesnippet{}`)

> [!CAUTION]
> `\verbinlinesnippet` dan `\inlinesnippet` tidak mendukung _word-wrap_. Jadi, perhatikan panjang baris perintah yang Anda masukkan dengan hasil yang tampil di PDF kompilasi LaTeX supaya baris perintah tidak menembus margin kertas.

Istilah sistem dan baris perintah yang ditampilkan akan di-_highlight_ sehingga tampilannya seolah-olah mirip _markdown_ `seperti teks ini`. Untuk memakainya, gunakan perintah `\verbinlinesnippet` atau `\inlinesnippet`.

**Contoh**

```tex
Sistem operasi Linux berbasis/berturunan dari Debian umumnya menggunakan 
\inlinesnippet{apt} sebagai pengelola paket aplikasinya. Dalam \inlinesnippet{apt}, 
daftar repositori kumpulan aplikasi tersimpan di \inlinesnippet{/etc/apt/sources.list}. 
Rutinitas yang perlu dilakukan setelah beres menginstal sistem operasi ini adalah 
memperbarui daftar kesediaan aplikasi dengan menjalankan perintah 
\inlinesnippet{sudo apt update}, kemudian memperbarui semua aplikasi ke versi yang 
lebih baru dengan perintah \inlinesnippet{sudo apt upgrade}. Perhatikan bahwa di sini 
kita tidak lagi memakai \inlinesnippet{apt-get} karena perintah itu sudah ketinggalan zaman.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/2711a7de-6b49-455a-b9e0-777a7032045f" />
</p>



<br><br>

# Blok Kode

## _Verbatim_

_Environment_ `verbatim` digunakan untuk menampilkan teks apa adanya dengan sederhana, menggunakan _font monospace_, dan tidak ada pemrosesan warna atau nomor baris.

> [!NOTE]
> _Environment_ `verbatim` tidak mendukung pemutusan baris/_word-wrap_. Perhatikan lagi kode yang ditulis agar jangan terlalu lebar sampai menembus margin.

> **Format**
> ```tex
> \begin{verbatim}
> ...
> \end{verbatim}
> ```
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `verbatim` sedang ber-_indent_ jauh.
> ```tex
>         % misalnya indent sampai segini
>         \begin{verbatim}
> ...
>         \end{verbatim}
> ```

**Contoh**

```tex
Lihatlah log/jejak perintah di bawah ini.

\begin{verbatim}
$ cd /var/www/html
$ sudo chown -R www-data:www-data .
$ sudo chmod -R 755 .
$ ls -lh
total 8.0K
-rw-r--r-- 1 www-data www-data 156 Jan 20 2026 index.php
-rw-r--r-- 1 www-data www-data  24 Jan 20 2026 info.php
\end{verbatim}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/a22c3dab-edfb-4bba-9f74-2d74c6885b32" />
</p>


## _Listing_ ![listings](https://img.shields.io/badge/listings-package?style=flat-square&logo=hackthebox&logoColor=white&color=darkslatewhite)

_Listings_ bisa memiliki bingkai/_frame_, nomor baris, dan pewarnaan sintaks kode tergantung pengaturan yang diinginkan.

> <picture>
> <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/e56df807-3841-4c26-868d-9886b6b1fd0b" />
> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/9cfe7a43-02f9-41b3-80dd-ba5c5881ff53" />
> <img width="16" />
> </picture>
> Pengaturan Bawaan _Template_
>
> - Bingkai atas-bawah (`frame={top|bottom}`)
> - Margin kiri (`xleftmargin=24pt`)
> - Margin kanan (`xrightmargin=24pt`)
> - Bagian atas dan bawah berjarak (`aboveskip=\baselineskip`, `belowskip=.9\baselineskip`)
> - Teks keterangan di bawah (`captionpos=b`)

### _Listing Tanpa Keterangan_

> **Format**
> ```tex
> \begin{lstlisting}
> ...
> \end{lstlisting}
> ```
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> 
> ```tex
>         % misalnya indent segini
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

**Contoh**

```tex
Lihatlah isi konfigurasi di bawah ini.

\begin{lstlisting}
# /etc/hostname
server-utama

# /etc/hosts
127.0.0.1   localhost
127.0.1.1   server-utama
192.168.1.10 database-server
\end{lstlisting}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/e7d8d122-3d0f-47a8-8057-12021b805010" />
</p>

### _Listing yang Disertai Keterangan_

> **Format**
> ```tex
> \begin{lstlisting}[caption={ISI_KETERANGAN}, label={KATA_TUNJUK}]
> ...
> \end{lstlisting}
> ```
> - Isilah `ISI_KETERANGAN` dengan keterangan kode.
> - Isilah `KATA_TUNJUK` dengan nama untuk direferensikan silang. Biasanya diawali dengan `code:` seperti `code:nama`
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> ```tex
>         % misalnya indent segini
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

Contoh

```tex
Lihatlah \autoref{code:port-firewall-terbuka}.

\begin{lstlisting}[caption={Daftar \textit{Port} yang Terbuka pada \textit{Firewall}}, label={code:port-firewall-terbuka}]
22/tcp      ALLOW    Anywhere
80/tcp      ALLOW    Anywhere
443/tcp     ALLOW    Anywhere
22/tcp (v6) ALLOW    Anywhere (v6)
\end{lstlisting}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8a941c16-b2fd-4994-9e81-e239c5522728" />
</p>

### _Listing yang Disertai Keterangan dan Sumber_

> **Format**
> ```tex
> \begin{lstlisting}[caption={ISI_KETERANGAN}, label={KATA_TUNJUK}]
> ...
> \end{lstlisting}
> \lstsource{SUMBER}
> ```
> - Isilah `ISI_KETERANGAN` dengan keterangan kode.
> - Isilah `KATA_TUNJUK` dengan nama untuk direferensikan silang. Biasanya diawali dengan `code:` seperti `code:nama`
> - Isilah `SUMBER` dengan sumber perolehan kodenya.
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> ```tex
>         % misalnya indent segini
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

Contoh

```tex
Lihatlah \autoref{code:port-firewall-terbuka}.

\begin{lstlisting}[caption={Daftar \textit{Port} yang Terbuka pada \textit{Firewall}}, label={code:port-firewall-terbuka}]
info:    Showing logs for out.js
data:    Mon, 27 Aug 2012 00:32:51 GMT one
data:    Mon, 27 Aug 2012 00:32:53 GMT one
data:    Mon, 27 Aug 2012 00:32:54 GMT one
... 97 more lines
info:    Showing logs for out.js
data:    Mon, 27 Aug 2012 00:32:57 GMT two
data:    Mon, 27 Aug 2012 00:32:59 GMT two
data:    Mon, 27 Aug 2012 00:33:00 GMT two
...97 more lines
\end{lstlisting}
\lstsource{\url{https://gist.github.com/jlank/3484684}}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8f8f492a-5a43-495e-a584-3b88b4ee733b" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber kode harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia kode di dalam daftar pustaka, kemudian referensikan silang di dalam `\lstsource` dengan perintah:
> 
> - `\citeA` (apacite), `\citet` (natbib), atau `\textcite` (biblatex murni) untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` (apacite), `\citealp` (natbib), atau `\nptextcite` (biblatex murni) untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Kode dari GitHub Gist**
> ```tex
> @online{jlank-2012:sample-log-output,
>     author = {John Lancaster},
>     year = 2012,
>     month = aug,
>     day = 27,
>     title = {Sample log output},
>     publisher = {GitHub Gist},
>     url = {https://gist.github.com/jlank/3484684}
> }
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{code:port-firewall-terbuka}.
> 
> \begin{lstlisting}[caption={Daftar \textit{Port} yang Terbuka pada \textit{Firewall}}, label={code:port-firewall-terbuka}]
> info:    Showing logs for out.js
> data:    Mon, 27 Aug 2012 00:32:51 GMT one
> data:    Mon, 27 Aug 2012 00:32:53 GMT one
> data:    Mon, 27 Aug 2012 00:32:54 GMT one
> ... 97 more lines
> info:    Showing logs for out.js
> data:    Mon, 27 Aug 2012 00:32:57 GMT two
> data:    Mon, 27 Aug 2012 00:32:59 GMT two
> data:    Mon, 27 Aug 2012 00:33:00 GMT two
> ...97 more lines
> \end{lstlisting}
> \lstsource{\citeNP{jlank-2012:sample-log-output}} %<-- referensi silang sumber
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/2f511b1f-29fa-44d8-9ff9-a166381dd238" />
> </p>

## _Listing_ Berintegrasi _Tcolorbox_

### Polosan

Environment `lstcode`

### Disertai Keterangan

Environment `lstcodecap`



<br><br>

# Pendekorasian Kode Program

## Kode Berwarna dengan Penyorotan Sintaks sesuai Bahasa Program

Tambahkan pengaturan `language` di dalam bagian bertanda siku `[]` seperti format ini.

> **Format**
> ```tex
> \begin{lstlisting}[language={BAHASA_PROGRAM}]
> ...
> \end{lstlisting}
> ```
>
> `BAHASA_PROGRAM` diisi dengan nama bahasa pemrograman. 

- Ada nama bahasa program yang bisa ditulis langsung. Misalnya ingin memakai penyorotan sintaks bahasa HTML, maka dapat ditulis `[language={HTML}]` di pengaturan _Listing_.
- Ada nama bahasa program yang perlu ditulis `[DIALEK]NAMA`. Misalnya ingin memakai penyorotan sintaks bahasa LaTeX dan memakai dialek TeX, maka dapat ditulis `[language={[TeX]LaTeX}]` di pengaturan _Listing_.

Bahasa pemrograman (dan dialeknya) yang didukung dan yang ditambahkan _template_ ini dapat dilihat pada tabel di bawah ini.

<details>
<summary>Tabel bahasa pemrograman yang tersedia dalam bawaan <code>lstlisting</code></summary>
<div align="center">

| Dialek | Bahasa Program |
| -----: | :------------- |
| R/2 4.3, R/2 5.0, R/3 3.1, R/3 4.6C, **R/3 6.10** | ABAP |
| - | ACM |
| - | ACMscript |
| - | ACSL |
| **2005**, 83, 95 | Ada |
| 60, **68** | Algol |
| - | Ant |
| Motorola68k, riscv, x86masm | Assembler |
| **gnu**, POSIX | Awk |
| - | bash |
| **Visual** | Basic |
| **ANSI**, Handel, Objective, Sharp | C |
| 11, ANSI, GNU, **ISO**, Visual | C++ |
| **light**, Objective | Caml |
| - | CIL |
| - | Clean |
| - | CMake |
| 1974, **1985**, ibm | Cobol |
| - | Comal 80 |
| **WinXP** | command.com |
| - | Comsol |
| - | csh |
| - | Delphi |
| - | Eiffel |
| - | Elan |
| - | elisp |
| - | erlang |
| - | Euphoria |
| 03, 08, 18, 77, 90, **95** | Fortran |
| - | GAP |
| - | GCL |
| - | Gnuplot |
| - | Go |
| - | hansl |
| - | Haskell |
| - | HTML |
| empty, **CORBA** | IDL |
| - | Inform |
| empty, **AspectJ** | Java |
| - | JVMIS |
| - | ksh |
| - | Lingo |
| empty, **Auto** | Lisp |
| - | LLVM |
| - | Logo |
| 5.0, 5.1, 5.2, **5.3** | Lua |
| empty, **gnu** | make |
| 1.0, **11.0**, 3.0, 5.2 | Mathematica |
| empty, 5.1 | Matlab |
| - | Mercury |
| - | MetaPost |
| - | Miranda |
| - | Mizar |
| - | ML |
| - | Modula-2 |
| - | MuPAD |
| - | NASTRAN |
| - | Oberon-2 |
| **decorative**, **OMG** | OCL |
| - | Octave |
| - | OORexx |
| - | Oz |
| Borland6, **Standard**, XSC | Pascal |
| - | Perl |
| - | PHP |
| - | PL/I |
| - | PostScript |
| - | Plasm |
| - | Prolog |
| - | POV |
| - | PSTricks |
| - | Promela |
| - | R |
| **2**, 3 | Python |
| empty, **VM/XA** | Rexx |
| - | Reduce |
| - | Ruby |
| - | RSL |
| - | SAS |
| empty, PLUS | S |
| - | Scilab |
| empty, 3.0 | Scala |
| - | SHELXL |
| - | sh |
| - | SPARQL |
| **67**, CII, DEC, IBM | Simula |
| - | Swift |
| - | SQL |
| empty, **tk** | tcl |
| AllLaTeX, common, LaTeX, **plain**, primitive | TeX |
| - | Verilog |
| - | VBScript |
| **97** | VRML |
| empty, **AMS** | VHDL |
| - | XSLT |
| - | XML |

_Sumber: Dokumentasi The Listings Package v1.11 bagian 2.4_

</div>
</details>

<details>
<summary>Tabel bahasa program tambahan <code>lstlisting</code> yang ditambahkan <i>template</i> ini</summary>

| Bahasa Program Tambahan | Penulis |
| ----------------------- | ------- |
| JavaScript              | [ghammock](https://github.com/ghammock/LaTeX_Listings_JavaScript_ES6) |
| Rust                    | [denki](https://github.com/denki/listings-rust) |

</details>

**Contoh: Bahasa Python**

```tex
Lihatlah kode di bawah ini.

\begin{lstlisting}[language=Python]
import pandas as pd

def hitung_rata_rata(file_csv):
    df = pd.read_csv(file_csv)
    rata_rata = df['nilai'].mean()
    if rata_rata > 75:
        return f"Lulus dengan nilai {rata_rata}"
    else:
        return "Remedial"

print(hitung_rata_rata('data_mahasiswa.csv'))
\end{lstlisting}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/20e20601-7041-406d-9eb7-95d7c0ad7044" />
</p>


## Kode Bernomor

Style `numbered`

## LST Code: Kode Bernomor 

Style `lstcodenumbered`