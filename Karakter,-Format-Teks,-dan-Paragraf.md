<h1 align="center">Karakter</h1>



## Karakter Khusus

Dalam LaTeX, cara mengetik karakter tertentu berbeda dengan pengolah kata biasa (_word processor_). Hal ini karena LaTeX adalah sebuah bahasa pemrograman dokumen, yang beberapa karakternya memiliki "tugas khusus" sebagai bagian dari instruksi kode. Terdapat 10 karakter yang tidak bisa Anda ketik secara langsung karena merupakan bagian dari fungsi kode LaTeX. Jika Anda mengetiknya begitu saja, LaTeX akan menganggapnya sebagai perintah dan dokumen Anda akan gagal dikompilasi.

Untuk memunculkan karakter ini sebagai teks biasa, Anda harus menambahkan tanda garis miring terbalik (_backslash_) `\` di depannya.

Karakter | Cara Menulis di LaTeX | Fungsi Aslinya dalam Kode
-- | -- | --
& | `\&` | Penyeimbang kolom pada tabel atau align.
% | `\%` | Membuat komentar (teks setelahnya tidak terbaca).
$ | `\$` | Membuka/menutup mode matematika.
\# | `\#` | Parameter dalam pembuatan perintah baru.
_ | `\_` | Membuat huruf bawah (_subscript_) dalam lingkungan matematika.
{ | `\{` | Membuka argumen perintah.
} | `\}` | Menutup argumen perintah.
~ | `\textasciitilde` | Membuat spasi yang tidak bisa diputus (_non-breaking space_).
^ | `\textasciicircum` | Membuat huruf atas (_superscript_) dalam lingkungan matematika.
\ | `\textbackslash` | Digunakan untuk perintah.


## Tanda Petik yang Seharusnya

Berbeda dengan _word processor_ yang memiliki fitur _Smart Quotes_ otomatis, LaTeX sangat teliti dalam membedakan mana petik pembuka dan mana petik penutup. Jika Anda hanya menggunakan tanda petik satu `'` dan dua `"` di keyboard, hasilnya di PDF akan terlihat sebagai petik penutup di kedua sisinya.

### _Petik Tunggal_

Tanda petik tunggal dibuka dengan satu _backtick_ `` ` `` dan ditutup dengan satu tanda petik tunggal `'`.

```tex
Nama `Universitas Terbuka', terinspirasi dari nomenklatur The Open University di Inggris, mencerminkan semangat yang diusung dalam menyelenggarakan sistem pendidikannya, yakni Pendidikan Terbuka dan Jarak Jauh.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/c5bc91bf-d112-47f9-8043-07eeae599706" />
</p>

### _Petik Ganda_

Tanda petik ganda dibuka dengan dua _backtick_ ``` `` ``` dan ditutup dengan dua tanda petik tunggal `''`.

```tex
Nama ``Universitas Terbuka'', terinspirasi dari nomenklatur The Open University di Inggris, mencerminkan semangat yang diusung dalam menyelenggarakan sistem pendidikannya, yakni Pendidikan Terbuka dan Jarak Jauh.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/0630421a-f5c3-46bc-a0ba-1b818699c434" />
</p>


## Tanda Strip dan Hubung

LaTeX memiliki tiga jenis panjang garis strip yang digunakan untuk tujuan yang berbeda.

### _Tanda Hubung (Hyphen)_

Tanda hubung ditulis dengan `-`.

- `Makan-makan`
- `Pra-musim liga sepak bola`
- `Pasca-bencana banjir`
- `Transportasi antar-kota`

### _Tanda Hubung Rentang (En-Dash)_

> [!NOTE]
> Bahasa Indonesia umumnya tidak memakai _en-dash_, melainkan memakai tanda hubung (_hyphen_) atau tanda pisah (_em-dash_) untuk rentang.

_En-dash_ digunakan untuk jarak (dari ... sampai ...), rentang angka, atau rentang halaman. _En-dash_ ditulis dengan `--`.

- `Kereta cepat Jakarta--Bandung`
- `9|Pinang Ranti--Pluit`
- `Tuang 100--200ml minyak goreng`
- `Halaman 90--98`

### _Tanda Pisah (Em-Dash)_

_Em-dash_ digunakan untuk tanda jeda atau kalimat sisipan. _Em-dash_ ditulis dengan `---`.

- `Sambutlah Dia---Yang Mulia`
- `Dia melihat sampah di sungai---bungkus plastik, botol, dan gabus terbawa bersama arus air`
- `Ada tiga prinsip sistem komputer utama---masukan, proses, dan keluaran`





<br><br><br><br>
<h1 align="center">Format Teks</h1>



## Format Teks Dasar

### _Normal_

Untuk membuat teks normal, cukup tulis saja seperti biasa.
```tex
Teks biasa akan tampil seperti ini.

Katakanlah ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah orang kecil.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/2f1a66d8-03c8-4495-b35c-bd226c28c697" />
</p>

> Untuk menulis teks biasa dalam lingkungan matematika, gunakan perintah `\text`, sebab semua huruf yang diketik di lingkungan matematika akan tampil sebagai variabel (_italic_).
> ```tex
> \[
>     \text{Waktu} = \frac{\text{Jarak Tempuh}}{\text{Kecepatan}}
> \]
> ```
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/51bab896-df6f-4435-a625-88dc6c25a00f" />
> </p>

### _Bold (Tebal)_

Untuk membuat teks tebal, gunakan perintah `\textbf` atau bisa juga menekan `CTRL`+`B` di LaTeX _Editor_.

```tex
\textbf{Teks biasa akan tampil seperti ini.}

\textbf{Katakanlah} ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \textbf{orang kecil}.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/430ae91f-48ca-4de0-88ce-d6e94ce800e0" />
</p>

### _Italic_ (Miring)

Untuk membuat teks _italic_, gunakan perintah `\textit` atau bisa juga menekan `CTRL`+`I` di LaTeX _Editor_.

```tex
\textit{Teks biasa akan tampil seperti ini.}

\textit{Katakanlah} ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \textit{orang kecil}.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/7a80fb61-804d-4279-9883-2ef00bdee9ad" />
</p>

### _Underline (Bergaris Bawah)_

Untuk membuat teks bergaris bawah, gunakan perintah `\underline`.

```tex
\underline{Teks biasa akan tampil seperti ini.}

\underline{Katakanlah} ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \underline{orang kecil}.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/a4705744-d53f-4fa6-88c6-03a6423109e2" />
</p>

> [!NOTE]
> Huruf-huruf _descender_ seperti g, j, p, q, dan y akan mendorong garisnya lebih ke bawah lagi sehingga garisnya tidak memiliki posisi ketinggian yang sama dengan lainnya.
> 
> Untuk mengatasi masalah ini, gunakan perintah `\smash`, baik pada huruf _descender_ saja maupun untuk semua teks yang bergaris bawah.
>
> ```tex
> \underline{Teks biasa akan tam\smash{p}il se\smash{p}erti ini.}
> 
> \underline{Katakanlah} ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \underline{oran\smash{g} kecil}.
> ``` 
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/8d910871-70f7-4f69-82b2-58fd7eb1490c" />
> </p>
> 
> ```tex
> \underline{\smash{Teks biasa akan tampil seperti ini.}}
> 
> \underline{Katakanlah} ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \underline{\smash{orang kecil}}.
> ```
>
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/8d910871-70f7-4f69-82b2-58fd7eb1490c" />
> </p>

### _Superscript_

Untuk membuat teks _superscript_, gunakan perintah `\textsuperscript`.

```tex
\textsuperscript{Teks biasa akan tampil seperti ini.}

Katakanlah ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \textsuperscript{orang kecil}.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/8c0f7078-1eed-4c05-9536-91aa4aae67c3" />
</p>

### _Subscript_

Untuk membuat teks _subscript_, gunakan perintah `\textsubscript`.

```tex
\textsubscript{Teks biasa akan tampil seperti ini.}

Katakanlah ada seseorang yang meleceti kendaraan orang lain atas keteledorannya sendiri. Ketika pemilik, yang kendaraannya telah lecet, meminta pertanggungjawaban kepada dia, dia berusaha mengelaknya dengan menggunakan kalimat sakral yang menyatakan bahwa dia adalah \textsubscript{orang kecil}.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/e14abee5-ac54-4d90-b1ca-1f04c07a0e80" />
</p>





## Jenis _Font/Typeface_

### _Serif_

Kebanyakan karya tulis di Indonesia, bahkan untuk jawaban tugas, lebih ditekankan untuk memakai _font_ seperti Times New Roman sebagai _font_ utamanya. _Font_ tersebut tergolong dalam jenis _serif_ karena memiliki kaki-kaki.

Untuk memakai _font serif_, cukup tulis saja seperti teks biasa karena sudah disetel otomatis. Perintah yang sebenarnya adalah `\textrm`.

```tex
Bacalah teks di bawah ini untuk melihat pengujian tampilan.

Teks ini ditulis dengan memakai huruf berjenis serif. Adapun sebutan selain serif adalah roman, yang umumnya disematkan pada beberapa nama huruf seperti Times Roman, Times New Roman, Latin Modern Roman, Computer Modern Roman, dan lain sebagainya.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/4fa8f07b-dcc0-4f3d-8e25-383da0579358" />
</p>

### _Sans-Serif_

Mengingat dari kebudayaan dan aturan _font serif_, _font sans-serif_ seakan-akan jarang digunakan. Di LaTeX, _sans-serif_ umumnya dipakai untuk menonjolkan perbedaan pada _heading_/subjudul; keterangan pada lampiran gambar, tabel, kode program, dll; serta menandai istilah teknis atau navigasi sehingga bagian-bagian tersebut menjadi bacaan terpisah dari narasi.

Untuk memakai _font sans-serif_, gunakan perintah `\textsf`.

```tex
\textsf{Bacalah teks di bawah ini untuk melihat pengujian tampilan.}

Katalog Universitas Terbuka dapat diperoleh dengan mengunjungi situs resmi Universitas Terbuka. Setelah halamannya tampil, lihatlah pada bagian atas dan klik \textsf{Akademik}, lalu pilih \textsf{Katalog} di bagian kanan. Setelah halaman katalog tampil, silakan pilih \textsf{Program Diploma dan Sarjana} dan Anda akan memperoleh tiga katalog yang dapat dipilih.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/984b4153-5686-4913-956f-8e6be63f998e" />
</p>

### _Monospace_

_Font monospace_ umumnya dipakai dalam istilah sistem komputer, seperti nama _file_, lokasi direktori, potongan kode, baris perintah, dan istilah lainnya. Pada dokumen tercetak, _font monospace_ sangat dianjurkan untuk digunakan menulis URL _link_ supaya pembaca tidak merasa kesulitan saat mengetikkan URL dari dokumen tercetak tersebut.

Untuk memakai _font monospace_, gunakan perintah `\texttt`.

```tex
\texttt{Bacalah teks di bawah ini untuk melihat pengujian tampilan.}

Sistem operasi berbasis Arch Linux umumnya menggunakan \texttt{pacman} sebagai pengelola paketnya. Konfigurasi \texttt{pacman} tersimpan di \texttt{/etc/pacman.conf}, yang umumnya berisi daftar repositori semua aplikasi yang dibutuhkan. Selain \texttt{pacman}, ada juga pengeola paket seperti \texttt{yaru} dan \texttt{yay} untuk memperoleh mayoritas aplikasi sehari-hari melalui Arch User Repository (AUR).
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/59a1aa5a-d865-4e90-82d7-1ff6785d1dc6" />
</p>

> [!NOTE]
> `\texttt` tidak dapat mengisolasi karakter sensitif maupun kode yang dapat bentrok dengan kode LaTeX. Untuk mengatasinya, gunakan perintah `\verb`, `\lstinline`, atau lainnya dengan membaca Wiki [Baris Kode dan Kode Program.](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Kode-Program,-Baris-Perintah,-dan-Istilah-Teknis-Sistem#inline-cara-klasik-dengan-texttt-verb-atau-lstinline)





<br><br><br><br>
<h1 align="center">Baris dan Paragraf</h1>


## Baris Baru (Penggal)

Untuk membuat baris baru yang langsung memotong, gunakan `\\`.

```tex
Teks ini adalah baris pertama. \\
Teks ini adalah baris kedua. \\
Teks ini adalah baris ketiga.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/f5bd0481-0f3d-4de4-b016-3f541d853ae3" />
</p>


## Baris Baru (Melebar)

Untuk membuat baris baru yang dapat melebar menyesuaikan rata kanan-kiri, gunakan perintah `\linebreak`.

```tex
Teks ini adalah baris pertama yang dibuat melebar supaya pas rata kanan-kiri. \linebreak
Teks ini adalah baris kedua yang dibuat melebar supaya pas rata kanan-kiri. \linebreak
Teks ini adalah baris ketiga.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/aa36f114-771e-4299-9524-859cda64d7d3" />
</p>

> [!CAUTION]
> `\linebreak` dapat merusak tampilan spasi saat digunakan pada kalimat yang terlalu pendek.
> 
> ```tex
> Teks ini adalah baris pertama. \linebreak
> Teks ini adalah baris kedua. \linebreak
> Teks ini adalah baris ketiga.
> ```
> <p align="center">
> <img width="70%" src="https://github.com/user-attachments/assets/e9a03962-887f-4ab3-ae78-a201f2641006" />
> </p>


## Paragraf Baru

Untuk membuat paragraf baru, cukup tekan `Enter` dua kali sehingga melongkapi satu baris seperti ini.

```tex
Teks ini adalah baris pertama. Teks ini juga termasuk di dalam paragraf pertama. Teks yang semakin panjang akan membentuk paragraf, yang tampil seperti ini.

Teks ini adalah baris kedua. Teks ini juga termasuk di dalam paragraf kedua. Teks yang semakin panjang akan membentuk paragraf, yang tampil seperti ini.

Teks ini adalah baris ketiga. Teks ini juga termasuk di dalam paragraf ketiga. Teks yang semakin panjang akan membentuk paragraf, yang tampil seperti ini.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/980d3554-5a7f-4b42-b1c3-fcf3d43f64ec" />
</p>





<br><br><br><br>
<h1 align="center">Format Paragraf</h1>



## Normal

Paragraf di _template_ ini telah disetel supaya paragraf pertama (di bawah _heading_) tidak menjorok ke dalam. Anda hanya perlu menuliskan teksnya seperti biasa.

```tex
Goresan itu memanjang, kontras, dan menyakitkan mata, membelah kilap cat mobil sedan yang terparkir rapi di bahu jalan. Di sampingnya, seorang pria berdiri mematung dengan sepeda motor yang stangnya masih menyentuh bodi kendaraan tersebut. Alih-alih mencari pemiliknya dengan rasa bersalah, ia justru sibuk mengusap-usap bagian yang lecet dengan ludah, seolah-olah cairan itu memiliki keajaiban untuk menghapus dosa kecerobohannya sebelum ada mata yang menangkap basah aksinya.

Ketika sang pemilik mobil akhirnya datang dan menuntut penjelasan dengan nada bicara yang masih berusaha tenang, raut wajah pria itu berubah seketika. Tak ada permintaan maaf yang tulus atau niat untuk berdiskusi soal biaya perbaikan; yang ada hanyalah lipatan dahi yang dipaksakan dan gestur tubuh yang mendadak lunglai. Ia mulai memasang tameng tak kasat mata, sebuah narasi lama yang selalu berhasil membelokkan logika ke arah simpati palsu, mempersiapkan diri untuk mengeluarkan jurus pamungkas yang paling sulit didebat.

``Ya ampun, Pak, teganya menagih saya sebanyak itu,'' ucapnya sambil memasang wajah paling memelas yang bisa ia rakit. Ia menghela napas panjang, memastikan suaranya terdengar bergetar seolah seluruh beban dunia sedang menimpanya saat itu juga. Dengan nada yang merendah namun tajam menyalahkan keadaan, ia akhirnya mengucapkan kalimat sakral yang seolah memberinya izin untuk lepas tanggung jawab: ``Tolonglah, Pak, jangan dipersulit, saya ini cuma orang kecil.''
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/d8094d59-57aa-410e-ba72-a134bd6a5e7f" />
</p>


## Tidak Menjorok (_No Indent_)

Untuk membuat paragraf tidak menjorok, tambahkan `\noindent` di bagian paling awal dari tulisan Anda.

```tex
\noindent Goresan itu memanjang, kontras, dan menyakitkan mata, membelah kilap cat mobil sedan yang terparkir rapi di bahu jalan. Di sampingnya, seorang pria berdiri mematung dengan sepeda motor yang stangnya masih menyentuh bodi kendaraan tersebut. Alih-alih mencari pemiliknya dengan rasa bersalah, ia justru sibuk mengusap-usap bagian yang lecet dengan ludah, seolah-olah cairan itu memiliki keajaiban untuk menghapus dosa kecerobohannya sebelum ada mata yang menangkap basah aksinya.

\noindent Ketika sang pemilik mobil akhirnya datang dan menuntut penjelasan dengan nada bicara yang masih berusaha tenang, raut wajah pria itu berubah seketika. Tak ada permintaan maaf yang tulus atau niat untuk berdiskusi soal biaya perbaikan; yang ada hanyalah lipatan dahi yang dipaksakan dan gestur tubuh yang mendadak lunglai. Ia mulai memasang tameng tak kasat mata, sebuah narasi lama yang selalu berhasil membelokkan logika ke arah simpati palsu, mempersiapkan diri untuk mengeluarkan jurus pamungkas yang paling sulit didebat.

\noindent ``Ya ampun, Pak, teganya menagih saya sebanyak itu,'' ucapnya sambil memasang wajah paling memelas yang bisa ia rakit. Ia menghela napas panjang, memastikan suaranya terdengar bergetar seolah seluruh beban dunia sedang menimpanya saat itu juga. Dengan nada yang merendah namun tajam menyalahkan keadaan, ia akhirnya mengucapkan kalimat sakral yang seolah memberinya izin untuk lepas tanggung jawab: ``Tolonglah, Pak, jangan dipersulit, saya ini cuma orang kecil.''
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/61c1663d-3c3a-4fec-89c2-95218262ef4d" />
</p>


## Kutipan

Untuk membuat paragraf kutipan, gunakan _environment_ `quote`.

> Contoh pemakaian `quote` ada di paragraf kedua.

```tex
Pemilik mobil itu terdiam, menatap ke arah goresan yang kini justru semakin buram akibat bekas usapan ludah dan debu yang bercampur. Ia memperhatikan detail motor itu---kabel yang menjuntai, jok yang sobek, dan kepulan asap tipis dari knalpotnya---lalu beralih menatap wajah pria di hadapannya. Sang pemilik mobil menyadari bahwa di jalanan ini, status sosial seringkali dijadikan senjata untuk menumpulkan tajamnya tanggung jawab moral. Ketegangan itu pecah ketika seorang saksi mata dari kedai kopi di seberang jalan berteriak menyahut, seolah bosan dengan skenario yang terus berulang di trotoar tersebut.

\begin{quote}
    ``Masalahnya bukan soal besar atau kecilnya orang, tapi soal besar atau kecilnya nyali untuk mengakui kesalahan tanpa harus menjual harga diri demi sepeser uang cat.''
\end{quote}

Kata-kata itu menghujam tepat ke ulu hati sang pengendara motor. Sang pemilik mobil hanya tersenyum tipis, sebuah senyum yang lebih menyakitkan daripada makian. Tanpa mengucap sepatah kata pun, sang pemilik mobil masuk ke dalam kendaraannya dan menyalakan mesin yang menderu halus. Ia membiarkan goresan panjang itu tetap di sana sebagai pengingat permanen bahwa kemiskinan harta tidak selalu berjalan beriringan dengan kekayaan budi. Ia melaju pergi, meninggalkan pria itu berdiri sendirian di bahu jalan, masih memegang stang motornya yang bergetar, terbungkus dalam keheningan yang kini terasa jauh lebih berat daripada tuntutan biaya perbaikan yang sebelumnya ia takuti.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/5b5386ac-95f2-4d52-a1c9-54ae1aca0932" />
</p>

## Kutipan: _Blockquote_ ![tcolorbox](https://img.shields.io/badge/tcolorbox-package?style=flat-square&logo=hackthebox&logoColor=white&color=dodgerblue)

### Ukuran Menjorok Biasa 

> [!IMPORTANT]
> `blockquote` adalah bagian dari `tcolorbox`. _Template_ ini sejak versi 2 tidak lagi memuat `tcolorbox` sebagai bawaan. Jika ingin menggunakannya, aktifkan dulu sesuai panduan di halaman [Panduan Pemakaian _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#package-yang-digunakan), bagian [_Package_ Opsional](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#opsional-nonaktif-bawaan).

Untuk membuat paragraf kutipan dengan kedalaman bawaan, gunakan _environment_ `blockquote`.

> Contoh pemakaian `quote` ada di paragraf kedua.

```tex
Pemilik mobil itu terdiam, menatap ke arah goresan yang kini justru semakin buram akibat bekas usapan ludah dan debu yang bercampur. Ia memperhatikan detail motor itu---kabel yang menjuntai, jok yang sobek, dan kepulan asap tipis dari knalpotnya---lalu beralih menatap wajah pria di hadapannya. Sang pemilik mobil menyadari bahwa di jalanan ini, status sosial seringkali dijadikan senjata untuk menumpulkan tajamnya tanggung jawab moral. Ketegangan itu pecah ketika seorang saksi mata dari kedai kopi di seberang jalan berteriak menyahut, seolah bosan dengan skenario yang terus berulang di trotoar tersebut.

\begin{blockquote}
    ``Masalahnya bukan soal besar atau kecilnya orang, tapi soal besar atau kecilnya nyali untuk mengakui kesalahan tanpa harus menjual harga diri demi sepeser uang cat.''
\end{blockquote}

Kata-kata itu menghujam tepat ke ulu hati sang pengendara motor. Sang pemilik mobil hanya tersenyum tipis, sebuah senyum yang lebih menyakitkan daripada makian. Tanpa mengucap sepatah kata pun, sang pemilik mobil masuk ke dalam kendaraannya dan menyalakan mesin yang menderu halus. Ia membiarkan goresan panjang itu tetap di sana sebagai pengingat permanen bahwa kemiskinan harta tidak selalu berjalan beriringan dengan kekayaan budi. Ia melaju pergi, meninggalkan pria itu berdiri sendirian di bahu jalan, masih memegang stang motornya yang bergetar, terbungkus dalam keheningan yang kini terasa jauh lebih berat daripada tuntutan biaya perbaikan yang sebelumnya ia takuti.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/a5fd0c53-5f45-4d0b-92db-d3bc39339ac8" />
</p>

### _Ukuran Menjorok Sama Seperti Paragraf_

> [!IMPORTANT]
> `indentbquote` adalah bagian dari `tcolorbox`. _Template_ ini sejak versi 2 tidak lagi memuat `tcolorbox` sebagai bawaan. Jika ingin menggunakannya, aktifkan dulu sesuai panduan di halaman [Panduan Pemakaian _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#package-yang-digunakan), bagian [_Package_ Opsional](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#opsional-nonaktif-bawaan).

Untuk membuat paragraf kutipan dengan kedalaman sama seperti ukuran _indent_ paragraf, gunakan _environment_ `indentbquote`.

> Contoh pemakaian `quote` ada di paragraf kedua.

```tex
Pemilik mobil itu terdiam, menatap ke arah goresan yang kini justru semakin buram akibat bekas usapan ludah dan debu yang bercampur. Ia memperhatikan detail motor itu---kabel yang menjuntai, jok yang sobek, dan kepulan asap tipis dari knalpotnya---lalu beralih menatap wajah pria di hadapannya. Sang pemilik mobil menyadari bahwa di jalanan ini, status sosial seringkali dijadikan senjata untuk menumpulkan tajamnya tanggung jawab moral. Ketegangan itu pecah ketika seorang saksi mata dari kedai kopi di seberang jalan berteriak menyahut, seolah bosan dengan skenario yang terus berulang di trotoar tersebut.

\begin{indentbquote}
    ``Masalahnya bukan soal besar atau kecilnya orang, tapi soal besar atau kecilnya nyali untuk mengakui kesalahan tanpa harus menjual harga diri demi sepeser uang cat.''
\end{indentbquote}

Kata-kata itu menghujam tepat ke ulu hati sang pengendara motor. Sang pemilik mobil hanya tersenyum tipis, sebuah senyum yang lebih menyakitkan daripada makian. Tanpa mengucap sepatah kata pun, sang pemilik mobil masuk ke dalam kendaraannya dan menyalakan mesin yang menderu halus. Ia membiarkan goresan panjang itu tetap di sana sebagai pengingat permanen bahwa kemiskinan harta tidak selalu berjalan beriringan dengan kekayaan budi. Ia melaju pergi, meninggalkan pria itu berdiri sendirian di bahu jalan, masih memegang stang motornya yang bergetar, terbungkus dalam keheningan yang kini terasa jauh lebih berat daripada tuntutan biaya perbaikan yang sebelumnya ia takuti.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/5254736e-8f50-4d86-b322-a3759847dfc9" />
</p>


## Kotak Teks (_Textbox_) ![tcolorbox](https://img.shields.io/badge/tcolorbox-package?style=flat-square&logo=hackthebox&logoColor=white&color=dodgerblue)

Untuk menyorot suatu bagian teks dengan bingkai kotak polos, gunakan _environment_ `textbox`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    

> [!IMPORTANT]
> `textbox` adalah bagian dari `tcolorbox`. _Template_ ini sejak versi 2 tidak lagi memuat `tcolorbox` sebagai bawaan. Jika ingin menggunakannya, aktifkan dulu sesuai panduan di halaman [Panduan Pemakaian _Template_](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#package-yang-digunakan), bagian [_Package_ Opsional](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Panduan-Pemakaian-Template-(Versi-2)#opsional-nonaktif-bawaan).

```latex
\begin{textbox}
    Ini adalah teks yang ditampilkan di dalam kotak bingkai polos.
\end{textbox}
```

`textbox` tergolong serba guna dan bisa dipakai untuk catatan tambahan, ringkasan singkat, atau informasi teks yang ingin dipisahkan dari paragraf biasa tanpa embel-embel sitasi atau penomoran.