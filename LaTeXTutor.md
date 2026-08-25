LaTeX Tutor merupakan tutorial penulisan kode untuk mengajari pemula cara menggunakan LaTeX (dan juga _template_ ini).



# Daftar Penyelesaian Praktik Mandiri

## Teks Matematika

### _Teks Matematika Inline_

Tantangan 1

```latex
Nilai dari persamaan kubik \(x^3 - 3x^2 - 4x + 12 = 0\) dapat ditentukan melalui metode pengelompokan suku untuk menemukan akar-akar pembentuknya. Persamaan akan diubah menjadi dua bagian, yaitu \((x^3 - 3x^2) - (4x - 12) = 0\). Pada kelompok pertama, \(x^{2}\) dikeluarkan menjadi \(x^2(x - 3)\), dan dari kelompok kedua akan dikeluarkan angka \(4\) menjadi \(-4(x - 3) = 0\). Karena kedua kelompok sekarang punya kurung yang sama yaitu \((x - 3)\), berarti bisa disatukan menjadi bentuk perkalian faktor \((x^2 - 4)(x - 3) = 0\).

Bentuk \((x^2 - 4)\) merupakan selisih kuadrat yang masih bisa dipecah menjadi \((x - 2)(x + 2)\). Dengan demikian, bentuk faktor sepenuhnya dari persamaan tersebut adalah \((x - 2)(x + 2)(x - 3) = 0\). Untuk menemukan jawaban, setiap faktor akan dibuat sama dengan nol, yaitu \(x - 2 = 0\), \(x + 2 = 0\), dan \(x - 3 = 0\). Dari sini, diperoleh tiga nilai penyelesaian terpisah untuk variabel tersebut. Nilai \(x\) yang memenuhi persamaan kubik di atas adalah \(x = 2\), \(x = -2\), atau \(x = 3\).
```

Tantangan 2

```latex
\begin{enumerate}[leftmargin=0.5cm]
    \item Integral Tentu: \(\displaystyle \int_{a}^{b} f(x) \, \mathrm{d}x = F(b) - F(a)\)
    
    \item Limit Jumlah Riemann sebagai landasan teoritis integral: \(\displaystyle \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*) \Delta x\)
    
    \item Lebar Subinterval yang membagi domain secara merata: \(\displaystyle \Delta x = \frac{b-a}{n}\)
\end{enumerate}
```

### _Teks Matematika Display_

```latex
Dalam kalkulus integral, salah satu masalah mendasar adalah menghitung luas daerah yang dibatasi oleh fungsi kontinu, sumbu \(x\), serta dua garis vertikal. Misalkan kita memiliki sebuah fungsi linear sederhana, yaitu \(f(x) = 2x\). Kita ingin mencari luas daerah di bawah kurva tersebut pada interval dari \(x = 0\) hingga \(x = 3\).

Secara geometris, daerah ini membentuk sebuah segitiga siku-siku. Namun, untuk membuktikannya secara analitis, kita dapat menggunakan integral tentu. Definisi umum dari integral tentu untuk mencari luas daerah \(A\) adalah sebagai berikut:
\begin{equation}
    A = \int_{a}^{b} f(x)\, \mathrm{d}x \label{eq:integral}
\end{equation}

Dari \eqref{eq:integral}, dengan memasukkan fungsi \(f(x) = 2x\) dan batas interval \(a = 0\) serta \(b = 3\) ke dalam rumus di atas, kita mendapatkan bentuk integral spesifik untuk masalah ini:
\[A = \int_{0}^{3} 2x\, \mathrm{d}x\]
```

### _Teks Matematika Aligned_

```latex
Persamaan kuadrat \(x^2 - 6x + 5 = 0\) dapat diselesaikan dengan cara melengkapkan kuadrat sempurna.
\begin{align}
    x^2 - 6x + 5 &= 0 \nonumber \\
        x^2 - 6x &= -5 \label{eq:pindah-konstanta} \\
    x^2 - 6x + 9 &= -5 + 9 \label{eq:bentuk-kuadrat-sempurna} \\
       (x - 3)^2 &= 4 \nonumber \\
           x - 3 &= \pm \sqrt{4} \nonumber \\
               x &= 3 \pm 2 \nonumber
\end{align}

Konstanta dipindah ke ruas kanan seperti yang terlihat pada \eqref{eq:pindah-konstanta}. Berikutnya kedua ruas dijumlahkan dengan \(\left(\frac{-6}{2}\right)^2 = 9\) untuk membentuk kuadrat sempurna di ruas kiri. Ruas kiri diubah menjadi bentuk kuadrat sempurna \((x - 3)^2\) sehingga menghasilkan \eqref{eq:bentuk-kuadrat-sempurna}. Setelahnya, akar kuadrat pada kedua ruas ditarik untuk mendapatkan nilai \(x\). Karena hasilnya plus minus, maka nilai \(x\)-nya adalah \(x_1 = 5,\; x_2 = 1\).
```


## Media Pendukung

### _Gambar_

#### Sebaris dengan Teks (_Inline_)

```latex
Cara untuk mengubah foto profil Anda adalah diawali dengan membuka setelan, biasanya memencet menu hamburger \includegraphics[height=15pt, valign=m]{image/icon-menu.png} atau \textit{gear} \includegraphics[height=15pt, valign=m]{image/icon-gear.png}. Selanjutnya pilih Pengaturan Akun, lalu pencet gambar profil Anda dan akan muncul pilihan lagi. Anda bisa memilih mengambil \textit{selfie} dengan memencet kamera \includegraphics[height=15pt, valign=m]{image/icon-camera.png} atau memakai gambar yang sudah ada dengan memencet galeri \includegraphics[height=15pt, valign=m]{image/icon-images.png}.
```

#### Tanpa Keterangan

```latex
Proses menangkap suara dari sebuah \textit{amplifier} gitar elektrik tidak bisa dilakukan secara sembarangan. Suara yang keluar dari \textit{speaker} kabinet memiliki karakter unik pada tiap titiknya. Oleh karena itu, pemahaman tentang teknik penempatan mikrofon atau \textit{miking} menjadi kunci utama untuk mendapatkan hasil rekaman yang jernih, berkarakter, dan sesuai dengan kebutuhan aransemen lagu.

\noindent\includegraphics[width=0.7\linewidth, center]{image/amp-miking}

Siapkan peralatan mikrofon yang dinamis seperti yang banyak dipakai industri musik karena bisa merekam tekanan suara tinggi dari \textit{amplifier}. Letakkan mikrofon tepat pada bagian tengah kerucut dari \textit{speaker} dengan jarak 2 cm hingga 5 cm, lalu nanti tinggal diatur-atur saja posisinya sesuai karakter suara yang diinginkan. Pilihannya adalah posisi horizontal dan jarak seperti berikut.

Letakkan di posisi tengah \textit{speaker} untuk memperoleh suara yang tajam dan frekuensi \textit{mid} yang kuat. Kalau kurang suka dengan suara yang ``menonjol,'' mikrofon bisa digeser agak ke pinggir dari titik tengah \textit{speaker} untuk meredam ketajaman suaranya. Atur posisi antara tengah \textit{speaker} hingga pinggir \textit{speaker} sampai karakter suaranya dirasa pas.

Jarak mikrofon bisa memengaruhi karakter suara juga. Dekatkan mikrofon ke \textit{speaker} untuk memperoleh suara yang apa adanya dari \textit{amplifier}, kira-kira setara dengan suara yang didengar dengan mendekatkan kuping ke \textit{speaker}. Jauhkan mikrofon dari \textit{speaker} untuk membiarkan resonansi ruangan dan memperoleh suara gema tambahan dari ruangan Anda, kira-kira seperti suara yang Anda dengar dari agak jauh saat bermain.
```

#### Dengan Keterangan

```latex
Proses menangkap suara dari sebuah \textit{amplifier} gitar elektrik tidak bisa dilakukan secara sembarangan. Suara yang keluar dari \textit{speaker} kabinet memiliki karakter unik pada tiap titiknya. Oleh karena itu, pemahaman tentang teknik penempatan mikrofon atau \textit{miking} menjadi kunci utama untuk mendapatkan hasil rekaman yang jernih, berkarakter, dan sesuai dengan kebutuhan aransemen lagu.

\begin{figure}[!htbp]
    \centering
    \includegraphics[width=0.7\linewidth]{image/amp-miking}
    \caption{Teknik Todong Mikrofon (\textit{Miking}) ke \textit{Amplifier}}
    \label{fig:amp-miking}
    \figuresource{The Pro Audio Files}
\end{figure}

Siapkan peralatan mikrofon yang dinamis seperti yang banyak dipakai industri musik karena bisa merekam tekanan suara tinggi dari \textit{amplifier}. Sebagai permulaan, letakkan saja mikrofon tepat pada bagian tengah kerucut dari \textit{speaker} dengan jarak 2 cm hingga 5 cm seperti \autoref{fig:amp-miking}, lalu nanti tinggal diatur-atur saja posisinya sesuai karakter suara yang diinginkan. Pilihannya adalah mengatur posisi horizontal dan jarak seperti berikut.

\begin{figure}[!htbp]
    \centering
    \includegraphics[width=0.7\linewidth]{image/posisi-horizontal-amp-miking}
    \caption{Panduan Posisi Todong Mikrofon untuk Beragam Karakter Suara}
    \label{fig:posisi-horizontal-amp-miking}
    \figuresource{Richard Poitras (dengan Modifikasi)}
\end{figure}

Pengaturan posisi todong mikrofon dapat dilihat pada \autoref{fig:posisi-horizontal-amp-miking}. Letakkan di posisi tengah \textit{speaker} untuk memperoleh suara yang tajam dan frekuensi \textit{mid} yang kuat. Kalau kurang suka dengan suara yang ``menonjol,'' mikrofon bisa digeser agak ke pinggir dari titik tengah \textit{speaker} untuk meredam ketajaman suaranya. Atur posisi antara tengah \textit{speaker} hingga pinggir \textit{speaker} sampai karakter suaranya dirasa pas. Setelah beres, jarak mikrofon bisa diatur lagi untuk memperoleh ragam karakter suara gema seperti \autoref{fig:jarak-amp-miking}.

\begin{figure}[!htbp]
    \centering
    \includegraphics[width=0.7\linewidth]{image/jarak-amp-miking}
    \caption{Panduan Jarak Todong Mikrofon}
    \label{fig:jarak-amp-miking}
    \figuresource{Richard Poitras (dengan Modifikasi)}
\end{figure}

Jarak mikrofon bisa memengaruhi karakter suara juga. Dekatkan mikrofon ke \textit{speaker} untuk memperoleh suara yang apa adanya dari \textit{amplifier}, kira-kira setara dengan suara yang didengar dengan mendekatkan kuping ke \textit{speaker}. Jauhkan mikrofon dari \textit{speaker} untuk membiarkan resonansi ruangan dan memperoleh suara gema tambahan dari ruangan Anda, kira-kira seperti suara yang Anda dengar dari agak jauh saat bermain.
```

### _Tabel_

#### Daftar Sejajar (Tabel Tanpa Garis)

##### _Dengan `tabular`_

```latex
\begin{tabular}{@{}l@{\;:\;}l@{}}
    Nama             & Williasa Nugraha \\
    Alamat           & Pisangan, Jakarta Timur \\
    Nomor            & 08123456789 \\
    Status           & Jomblo \\
    Riwayat Penyakit & Tifus \\
\end{tabular}
```

##### _Dengan `tblr`_

Tantangan 1

```latex
\begin{tblr}{
        colspec={l c X}, 
        colsep=0pt, 
        column{2}={colsep=4pt}, 
        rowsep=0pt
    }
    Nama             &:& Williasa Nugraha \\
    Alamat           &:& Pisangan, Jakarta Timur \\
    Nomor            &:& 08123456789 \\
    Status           &:& Jomblo \\
    Riwayat Penyakit &:& Tifus \\
\end{tblr}
```

Tantangan 2

```latex
\[
    \int_{a}^{b} f(x)\, \mathrm{d}x = F(b) - F(a)
\]

\noindent Dengan keterangan:

\begin{tblr}{
        colspec={l c X}, 
        colsep=0pt, 
        column{2}={colsep=4pt},
        rowsep=0pt,
        column{1}={mode=dmath}
    }
    a    &:& Batas awal integral \\
    b    &:& Batas akhir integral \\
    f(x) &:& Fungsi yang akan diintegralkan \\
    \mathrm{d}x &:& Diferensial dari variabel \(x\) (menunjukkan integrasi terhadap \(x\)) \\
    F(x) &:& Fungsi anti-turunan dari \(f(x)\), melalui rumus \(F'(x) = f(x)\) \\
\end{tblr}
```