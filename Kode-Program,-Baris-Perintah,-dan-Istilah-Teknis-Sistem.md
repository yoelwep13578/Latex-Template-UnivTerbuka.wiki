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
> `\verbinlinesnippet` dan `\lstinlinesnippet` tidak mendukung _word-wrap_. Jadi, perhatikan panjang baris perintah yang Anda masukkan dengan hasil yang tampil di PDF kompilasi LaTeX supaya baris perintah tidak menembus margin kertas.

Istilah sistem dan baris perintah yang ditampilkan akan di-_highlight_ sehingga tampilannya seolah-olah mirip _markdown_ `seperti teks ini`. Untuk memakainya, gunakan perintah `\verbinlinesnippet` atau `\inlinesnippet`.

```tex
Sistem operasi Linux berbasis/berturunan dari Debian umumnya menggunakan \inlinesnippet{apt} sebagai pengelola paket aplikasinya. Dalam \inlinesnippet{apt}, daftar repositori kumpulan aplikasi tersimpan di \inlinesnippet{/etc/apt/sources.list}. Rutinitas yang perlu dilakukan setelah beres menginstal sistem operasi ini adalah memperbarui daftar kesediaan aplikasi dengan menjalankan perintah \inlinesnippet{sudo apt update}, kemudian memperbarui semua aplikasi ke versi yang lebih baru dengan perintah \inlinesnippet{sudo apt upgrade}. Perhatikan bahwa di sini kita tidak lagi memakai \inlinesnippet{apt-get} karena perintah itu sudah ketinggalan zaman.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/2711a7de-6b49-455a-b9e0-777a7032045f" />
</p>

# Kode Program