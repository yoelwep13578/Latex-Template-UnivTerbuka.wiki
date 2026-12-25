# Istilah Sistem dan Baris Perintah

## _Inline_: Cara Klasik dengan `\texttt`, `\verb`, atau `\lstinline`

Cara yang paling klasik untuk menyisipkan istilah sistem atau baris perintah yang ramah untuk dilihat & disalin adalah dengan memakai perintah `\texttt`.

```tex
Sistem operasi Linux berbasis/berturunan dari Debian umumnya menggunakan \texttt{apt} sebagai pengelola paket aplikasinya. Dalam \texttt{apt}, daftar repositori kumpulan aplikasi tersimpan di \texttt{/etc/apt/sources.list}. Rutinitas yang perlu dilakukan setelah beres menginstal sistem operasi ini adalah memperbarui daftar kesediaan aplikasi dengan menjalankan perintah \texttt{sudo apt update}, kemudian memperbarui semua aplikasi ke versi yang lebih baru dengan perintah \texttt{sudo apt upgrade}. Perhatikan bahwa di sini kita tidak lagi memakai \texttt{apt-get} karena perintah itu sudah ketinggalan zaman.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/44f7cc56-742c-4962-a7ca-0996b43f45c2" />
</p>

Perintah `\texttt` hanya mengubah _font_-nya menjadi _monospace_, tetapi tidak mengisolasi karakter yang memicu bentrok dengan bahasa kode LaTeX. Cara lain untuk menyisipkan istilah sistem atau baris perintah yang ramah untuk dilihat & disalin adalah dengan menggunakan perintah `\verb`.

Perintah \verb (_verbatim_) sangat berguna untuk menuliskan karakter khusus (seperti garis miring, tanda persen, atau _backslash_) tanpa perlu menggunakan _escape character_. Namun, kekurangannya adalah tidak mendukung pemutusan baris (_no word-wrap_). Jika perintah yang Anda tulis terlalu panjang hingga melewati batas margin, teks tersebut akan terus memanjang ke samping keluar dari kertas.

> **Format `\verb`**
> ```tex
> \verb| ... |
> ```
> Simbol `|` digunakan sebagai _delimiter_. Jika _delimiter_ ini bentrok dengan kode Anda, Anda dapat menggantinya dengan karakter lain (kanan kiri harus sama).

```tex
Untuk mengamankan \textit{server}, Anda bisa mengatur hak akses pada berkas konfigurasi kunci dengan perintah \verb|chmod 600 ~/.ssh/id_rsa|. Selain itu, periksa juga apakah layanan SSH sudah berjalan dengan memantau log pada berkas \verb|/var/log/auth.log|. Perhatikan bahwa perintah \verb|systemctl status ssh| harus memberikan hasil berupa \verb|active (running)| agar koneksi jarak jauh dapat dilakukan.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8eab6a80-f368-4b7a-b079-cd34f68e1bc0" />
</p>

Berdasarkan kelemahan perintah _inline verbatim_ di atas, cara terbaik untuk mengatasi kelemahan tersebut adalah menggunakan perintah `\lstinline`. Perintah `\lstinline` adalah solusi terbaik jika Anda harus menuliskan perintah _terminal_ atau baris kode yang sangat panjang, sebab akan melakukan pemutusan baris (_word-wrap_) jika teks sudah mencapai margin kanan, sehingga dokumen tetap terlihat rapi.

> **Format `\lstinline`**
> ```tex
> \lstinline| ... |
> ```
> Simbol `|` digunakan sebagai _delimiter_. Jika _delimiter_ ini bentrok dengan kode Anda, Anda dapat menggantinya dengan karakter lain (kanan kiri harus sama).

```tex
Dalam pengelolaan Docker, terkadang kita perlu membersihkan semua sumber daya yang tidak terpakai (seperti kontainer yang berhenti, jaringan yang tidak digunakan, dan cache pembuatan citra) dengan menjalankan perintah yang cukup panjang yaitu \lstinline|docker system prune --all --force --volumes|. Jika Anda ingin melihat penggunaan penyimpanan secara detail per kontainer, Anda bisa menggunakan perintah \lstinline|docker container ls --size --format "table {{.ID}}\t{{.Names}}\t{{.Size}}"|
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/ba927048-3986-4230-87ff-a5b31d3f73fb" />
</p>

## _Inline_: _Markdown's Style_

> [!CAUTION]
> `\verbinlinesnippet` dan `\inlinesnippet` tidak mendukung _word-wrap_. Jadi, perhatikan panjang baris perintah yang Anda masukkan dengan hasil yang tampil di PDF kompilasi LaTeX supaya baris perintah tidak menembus margin kertas.

Istilah sistem dan baris perintah yang ditampilkan akan di-_highlight_ sehingga tampilannya seolah-olah mirip _markdown_ `seperti teks ini`. Untuk memakainya, gunakan perintah `\verbinlinesnippet` atau `\inlinesnippet`.

```tex
Sistem operasi Linux berbasis/berturunan dari Debian umumnya menggunakan \inlinesnippet{apt} sebagai pengelola paket aplikasinya. Dalam \inlinesnippet{apt}, daftar repositori kumpulan aplikasi tersimpan di \inlinesnippet{/etc/apt/sources.list}. Rutinitas yang perlu dilakukan setelah beres menginstal sistem operasi ini adalah memperbarui daftar kesediaan aplikasi dengan menjalankan perintah \inlinesnippet{sudo apt update}, kemudian memperbarui semua aplikasi ke versi yang lebih baru dengan perintah \inlinesnippet{sudo apt upgrade}. Perhatikan bahwa di sini kita tidak lagi memakai \inlinesnippet{apt-get} karena perintah itu sudah ketinggalan zaman.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/2711a7de-6b49-455a-b9e0-777a7032045f" />
</p>



# Kode Program

## _Code Block Verbatim_

_Verbatim_ adalah cara paling dasar untuk menampilkan teks apa adanya. Semua karakter khusus akan ditampilkan persis seperti yang Anda ketik, menggunakan _font monospace_ tanpa pemrosesan warna atau nomor baris.

> [!NOTE]
> _Environment_ `verbatim` tidak mendukung _word-wrap_.

> **Format**
> ```tex
> \begin{verbatim}
> ...
> \end{verbatim}
> ```
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `verbatim` sedang ber-_indent_ jauh.
> ```tex
>         \begin{verbatim}
> ...
>         \end{verbatim}
> ```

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

## _Code Block Listings_ ![listings](https://img.shields.io/badge/listings-package?style=flat-square&logo=hackthebox&logoColor=white&color=darkslatewhite)

_Listings_ memiliki fitur yang lebih profesional seperti bingkai, nomor baris, dan pewarnaan sintaks kode.

### Polosan (_Plain Text_): Tanpa Keterangan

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
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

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

### Polosan (_Plain Text_): Dengan Keterangan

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
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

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

### Polosan (_Plain Text_): Dengan Keterangan dan Sumber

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
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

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
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Kode dari GitHub Gist**
> ```tex
> @online{jlank-2012:sample-log-output,
>     author = {John Lancaster},
>     year = 2012,
>     month = {Agustus},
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
> \lstsource{\citeNP{jlank-2012:sample-log-output}}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/2f511b1f-29fa-44d8-9ff9-a166381dd238" />
> </p>

### _Syntax-Highlighted_ Berdasarkan Bahasa Kode: Tanpa Keterangan

> **Format**
> ```tex
> \begin{lstlisting}[language=BAHASA_PROGRAM]
> ...
> \end{lstlisting}
> ```
> 
> - Isilah `BAHASA_PROGRAM` dengan bahasa program yang sesuai dengan kode Anda.
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> 
> ```tex
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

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

### _Syntax-Highlighted_ Berdasarkan Bahasa Kode: Dengan Keterangan

> **Format**
> ```tex
> \begin{lstlisting}[language=BAHASA_PROGRAM, caption={ISI_KETERANGAN}, label={KATA_TUNJUK}]
> ...
> \end{lstlisting}
> ```
> - Isilah `BAHASA_PROGRAM` dengan bahasa program yang sesuai dengan kode Anda.
> - Isilah `ISI_KETERANGAN` dengan keterangan kode.
> - Isilah `KATA_TUNJUK` dengan nama untuk direferensikan silang. Biasanya diawali dengan `code:` seperti `code:nama`
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> ```tex
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

```tex
Lihatlah \autoref{code:struktur-percabangan}.

\begin{lstlisting}[language=C++, caption={Implementasi Struktur Percabangan C++}, label={code:struktur-percabangan}]
#include <iostream>
using namespace std;

int main() {
    int angka;
    cout << "Masukkan angka: ";
    cin >> angka;

    if (angka % 2 == 0) {
        cout << "Angka genap" << endl;
    } else {
        cout << "Angka ganjil" << endl;
    }
    return 0;
}
\end{lstlisting}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/7c5d3454-318b-4a7c-8c5c-00c39db9de28" />
</p>

### _Syntax-Highlighted_ Berdasarkan Bahasa Kode: Dengan Keterangan dan Sumber

> **Format**
> ```tex
> \begin{lstlisting}[language=BAHASA_PROGRAM, caption={ISI_KETERANGAN}, label={KATA_TUNJUK}]
> ...
> \end{lstlisting}
> \lstsource{SUMBER}
> ```
> - Isilah `BAHASA_PROGRAM` dengan bahasa program yang sesuai dengan kode Anda.
> - Isilah `ISI_KETERANGAN` dengan keterangan kode.
> - Isilah `KATA_TUNJUK` dengan nama untuk direferensikan silang. Biasanya diawali dengan `code:` seperti `code:nama`
> - Isilah `SUMBER` dengan sumber perolehan kodenya.
> 
> `TAB` atau `SPACE` akan ikut terbaca sebagai bagian dari kode. Anda perlu menggeser kodenya ke paling kiri, bahkan jika _environment_ `lstlisting` sedang ber-_indent_ jauh.
> ```tex
>         \begin{lstlisting}
> ...
>         \end{lstlisting}
> ```

```tex
Lihatlah \autoref{code:baca-temperatur}.

\begin{lstlisting}[language=sh, caption={Pembacaan Data Temperatur CPU}, label={code:baca-temperatur}]
# Function to get temperature for target
get_temp() {
  if [[ "$target" == "allCPU" ]]; then
    sensors | grep -i 'Package id 0' | awk '{gsub(/\+/, "", $4); printf "%d", $4}'
  elif [[ "$target" == "overall" ]]; then
    sensors acpitz-acpi-0 | awk -F'[+:]' '/temp1/ {print $3}' | awk '{printf "%d", $1}'
  else
    sensors | grep -i "Core $target" | awk '{gsub(/\+/, "", $3); printf "%d", $3}'
  fi
}
\end{lstlisting}
\lstsource{\url{https://github.com/yoelwep13578/Resource-Viewer-Plasma-Widget}}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/69166f1c-8663-4d71-9b33-f5c6789b92de" />
</p>

> [!CAUTION]
> Dalam aturan penulisan karya tulis ilmiah, sumber kode harus dimasukkan ke dalam daftar pustaka. Untuk memenuhi aturan ini, Anda dapat menuliskan situs/sumber penyedia kode di dalam daftar pustaka, kemudian referensikan silang di dalam `\lstsource` dengan perintah:
> 
> - `\citeA` untuk memunculkan `NAMA (TAHUN)`. Contoh: Fitriani (2024)
> - `\citeauthor` untuk memunculkan `NAMA` saja. Contoh: Fitriani
> - `\citeNP` untuk memunculkan `NAMA, TAHUN`. Contoh: Fitriani, 2024
> 
> **Contoh di `reference.bib`: Sumber Kode dari GitHub**
> ```tex
> @online{yoeru-2024:resource-viewer,
>     author = {Yoeru},
>     year = 2024,
>     title = {{Resource-Viewer-Plasma-Widget}},
>     publisher = {GitHub},
>     url = {https://github.com/yoelwep13578/Resource-Viewer-Plasma-Widget}
> }
> ```
> 
> **Contoh di Isian Dokumen**
> ```tex
> Lihatlah \autoref{code:baca-temperatur}.
> 
> \begin{lstlisting}[language=sh, caption={Pembacaan Data Temperatur CPU}, label={code:baca-temperatur}]
> # Function to get temperature for target
> get_temp() {
>   if [[ "$target" == "allCPU" ]]; then
>     sensors | grep -i 'Package id 0' | awk '{gsub(/\+/, "", $4); printf "%d", $4}'
>   elif [[ "$target" == "overall" ]]; then
>     sensors acpitz-acpi-0 | awk -F'[+:]' '/temp1/ {print $3}' | awk '{printf "%d", $1}'
>   else
>     sensors | grep -i "Core $target" | awk '{gsub(/\+/, "", $3); printf "%d", $3}'
>   fi
> }
> \end{lstlisting}
> \lstsource{\citeNP{yoeru-2024:resource-viewer}}
> ```
> 
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/653985b2-93d5-4baa-9d7b-b2a7703b78a3" />
> </p>


## Code Block Listing Berintegrasi Tcolorbox

### Polosan

Environment `lstcode`

### Disertai Keterangan

Environment `lstcodecap`



<br><br><br>

# Pendekorasian Kode Program

## Listing: Kode Berwarna dengan Syntax Highlighting sesuai Bahasa Program

## Listing: Kode Bernomor

Style `numbered`

## LST Code: Kode Bernomor 

Style `lstcodenumbered`