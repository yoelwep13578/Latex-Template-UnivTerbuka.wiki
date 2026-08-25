<h1 align="center">Dasar-Dasar Penulisan Matematika</h1>
<img src="https://github.com/user-attachments/assets/04704d94-a80a-4015-bf9f-542bd711b25a" />

## Perintah Dasar Matematika LaTeX

### _Simbol Yunani_

Simbol Yunani sering digunakan dalam rumus fisika atau statistik. Hampir semua perintahnya mengikuti nama asli simbol tersebut.

| Nama | Perintah LaTeX | Output |
|------|----------------|--------|
| Alpha (huruf besar) | `\Alpha` | ![](https://latex.codecogs.com/svg.latex?\Alpha) |
| Alpha (huruf kecil) | `\alpha` | ![](https://latex.codecogs.com/svg.latex?\alpha) |
| Beta | `\beta` | ![](https://latex.codecogs.com/svg.latex?\beta) |
| Gamma (huruf besar) | `\Gamma` | ![](https://latex.codecogs.com/svg.latex?\Gamma) |
| Gamma (huruf kecil) | `\gamma` | ![](https://latex.codecogs.com/svg.latex?\gamma) |
| Delta (huruf besar) | `\Delta` | ![](https://latex.codecogs.com/svg.latex?\Delta) |
| Delta (huruf kecil) | `\delta` | ![](https://latex.codecogs.com/svg.latex?\delta) |
| Pi (huruf besar) | `\Pi` | ![](https://latex.codecogs.com/svg.latex?\Pi) |
| Pi (huruf kecil) | `\pi` | ![](https://latex.codecogs.com/svg.latex?\pi) |
| Sigma (huruf besar) | `\Sigma` | ![](https://latex.codecogs.com/svg.latex?\Sigma) |
| Sigma (huruf kecil) | `\sigma` | ![](https://latex.codecogs.com/svg.latex?\sigma) |
| Omega (huruf besar) | `\Omega` | ![](https://latex.codecogs.com/svg.latex?\Omega) |
| Omega (huruf kecil) | `\omega` | ![](https://latex.codecogs.com/svg.latex?\omega) |
| Theta (huruf besar) | `\Theta` | ![](https://latex.codecogs.com/svg.latex?\Theta) |
| Theta (huruf kecil) | `\theta` | ![](https://latex.codecogs.com/svg.latex?\theta) |

### _Operasi Matematika Dasar_ ![amsmath](https://img.shields.io/badge/amsmath-package?style=flat-square&logo=hackthebox&logoColor=white&color=crimson) ![xfrac](https://img.shields.io/badge/xfrac-package?style=flat-square&logo=hackthebox&logoColor=white&color=teal)

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Pecahan | `\frac{a}{b}` | ![](https://latex.codecogs.com/svg.latex?\frac{a}{b}) |
| Pecahan miring (paket `xfrac`) | `\sfrac{a}{b}` | ![](https://latex.codecogs.com/svg.latex?\sfrac{a}{b}) |
| Pangkat (superscript) | `a^{b}` | ![](https://latex.codecogs.com/svg.latex?a^{b}) |
| Subscript | `a_{b}` | ![](https://latex.codecogs.com/svg.latex?a_{b}) |
| Akar kuadrat | `\sqrt{a}` | ![](https://latex.codecogs.com/svg.latex?\sqrt{a}) |
| Akar ke-n | `\sqrt[n]{a}` | ![](https://latex.codecogs.com/svg.latex?\sqrt[n]{a}) |
| Penjumlahan | `a + b` | ![](https://latex.codecogs.com/svg.latex?a+b) |
| Pengurangan | `a - b` | ![](https://latex.codecogs.com/svg.latex?a-b) |
| Perkalian (titik) | `a \cdot b` | ![](https://latex.codecogs.com/svg.latex?a\cdot%20b) |
| Perkalian (silang) | `a \times b` | ![](https://latex.codecogs.com/svg.latex?a\times%20b) |
| Pembagian (garis miring) | `a / b` | ![](https://latex.codecogs.com/svg.latex?a/b) |
| Sama dengan | `a = b` | ![](https://latex.codecogs.com/svg.latex?a=b) |
| Tidak sama dengan | `a \neq b` | ![](https://latex.codecogs.com/svg.latex?a\neq%20b) |
| Kurang dari | `a < b` | ![](https://latex.codecogs.com/svg.latex?a<b) |
| Lebih dari | `a > b` | ![](https://latex.codecogs.com/svg.latex?a>b) |
| Kurang dari atau sama dengan | `a \leq b` | ![](https://latex.codecogs.com/svg.latex?a\leq%20b) |
| Lebih dari atau sama dengan | `a \geq b` | ![](https://latex.codecogs.com/svg.latex?a\geq%20b) |

### _Simbol dan Notasi Khusus_ ![amsmath](https://img.shields.io/badge/amsmath-package?style=flat-square&logo=hackthebox&logoColor=white&color=crimson)

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Tak hingga | `\infty` | ![](https://latex.codecogs.com/svg.latex?\infty) |
| Integral | `\int_{a}^{b} f(x) dx` | ![](https://latex.codecogs.com/svg.latex?\int_{a}^{b}f(x)dx) |
| Integral ganda | `\iint` | ![](https://latex.codecogs.com/svg.latex?\iint) |
| Integral triple | `\iiint` | ![](https://latex.codecogs.com/svg.latex?\iiint) |
| Turunan (d) | `\frac{d}{dx}` | ![](https://latex.codecogs.com/svg.latex?\frac{d}{dx}) |
| Turunan parsial | `\frac{\partial}{\partial x}` | ![](https://latex.codecogs.com/svg.latex?\frac{\partial}{\partial%20x}) |
| Sigma (penjumlahan) | `\sum_{i=1}^{n} a_i` | ![](https://latex.codecogs.com/svg.latex?\sum_{i=1}^{n}a_i) |
| Pi (perkalian) | `\prod_{i=1}^{n} a_i` | ![](https://latex.codecogs.com/svg.latex?\prod_{i=1}^{n}a_i) |
| Limit | `\lim_{x \to \infty} f(x)` | ![](https://latex.codecogs.com/svg.latex?\lim_{x\to\infty}f(x)) |
| Vektor | `\vec{v}` | ![](https://latex.codecogs.com/svg.latex?\vec{v}) |
| Matriks 2x2 | `\begin{pmatrix} a & b \\ c & d \end{pmatrix}` | <img alt="pmatrix" src="https://github.com/user-attachments/assets/07b65b5c-261b-472c-9485-bb44bb537819" /> |
| Matriks dengan kurung siku | `\begin{bmatrix} a & b \\ c & d \end{bmatrix}` | <img alt="bmatrix" src="https://github.com/user-attachments/assets/f29718af-4700-4f10-8d57-76c56a8e9638" /> |

### _Fungsi Matematika_

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Sinus | `\sin(x)` | ![](https://latex.codecogs.com/svg.latex?\sin(x)) |
| Cosinus | `\cos(x)` | ![](https://latex.codecogs.com/svg.latex?\cos(x)) |
| Tangen | `\tan(x)` | ![](https://latex.codecogs.com/svg.latex?\tan(x)) |
| Logaritma natural | `\ln(x)` | ![](https://latex.codecogs.com/svg.latex?\ln(x)) |
| Logaritma basis 10 | `\log_{10}(x)` | ![](https://latex.codecogs.com/svg.latex?\log_{10}(x)) |
| Logaritma | `\log(x)` | ![](https://latex.codecogs.com/svg.latex?\log(x)) |
| Eksponensial | `e^{x}` | ![](https://latex.codecogs.com/svg.latex?e^{x}) |
| Nilai mutlak | `\|x\|` | ![](https://latex.codecogs.com/svg.latex?\|x\|) |
| Faktorial | `n!` | ![](https://latex.codecogs.com/svg.latex?n!) |

### _Himpunan_

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Himpunan kosong | `\emptyset` | ![](https://latex.codecogs.com/svg.latex?\emptyset) |
| Anggota himpunan | `x \in A` | ![](https://latex.codecogs.com/svg.latex?x\in%20A) |
| Bukan anggota himpunan | `x \notin A` | ![](https://latex.codecogs.com/svg.latex?x\notin%20A) |
| Subset | `A \subset B` | ![](https://latex.codecogs.com/svg.latex?A\subset%20B) |
| Subset atau sama | `A \subseteq B` | ![](https://latex.codecogs.com/svg.latex?A\subseteq%20B) |
| _Union_/gabungan | `A \cup B` | ![](https://latex.codecogs.com/svg.latex?A\cup%20B) |
| _Intersection_/irisan | `A \cap B` | ![](https://latex.codecogs.com/svg.latex?A\cap%20B) |
| Untuk semua | `\forall x` | ![](https://latex.codecogs.com/svg.latex?\forall%20x) |
| Ada/terdapat | `\exists x` | ![](https://latex.codecogs.com/svg.latex?\exists%20x) |

### _Tanda Kurung dan Delimiter_

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Kurung biasa | `(a + b)` | ![](https://latex.codecogs.com/svg.latex?(a+b)) |
| Kurung siku | `[a + b]` | ![](https://latex.codecogs.com/svg.latex?[a+b]) |
| Kurung kurawal | `\{a + b\}` | ![](https://latex.codecogs.com/svg.latex?\{a+b\}) |
| Kurung yang menyesuaikan ukuran | `\left(\frac{a}{b}\right)` | ![](https://latex.codecogs.com/svg.latex?\left(\frac{a}{b}\right)) |
| Kurung siku yang menyesuaikan ukuran | `\left[\frac{a}{b}\right]` | ![](https://latex.codecogs.com/svg.latex?\left[\frac{a}{b}\right]) |
| Kurung kurawal yang menyesuaikan ukuran | `\left\{\frac{a}{b}\right\}` | <img alt="flex-curly" src="https://github.com/user-attachments/assets/7458e0cb-34df-419d-bdea-8f5d05b6d03b" /> |
| Lantai (_floor_) | `\lfloor x \rfloor` | ![](https://latex.codecogs.com/svg.latex?\lfloor%20x\rfloor) |
| Langit-langit (_ceiling_) | `\lceil x \rceil` | ![](https://latex.codecogs.com/svg.latex?\lceil%20x\rceil) |

### _Panah_

| Deskripsi | Perintah LaTeX | Output |
|-----------|----------------|--------|
| Panah kanan | `\rightarrow` atau `\to` | ![](https://latex.codecogs.com/svg.latex?\rightarrow) |
| Panah kiri | `\leftarrow` | ![](https://latex.codecogs.com/svg.latex?\leftarrow) |
| Panah kanan kiri | `\leftrightarrow` | ![](https://latex.codecogs.com/svg.latex?\leftrightarrow) |
| Panah kanan ganda | `\Rightarrow` | ![](https://latex.codecogs.com/svg.latex?\Rightarrow) |
| Panah kiri ganda | `\Leftarrow` | ![](https://latex.codecogs.com/svg.latex?\Leftarrow) |
| Menyebabkan | `\implies` | ![](https://latex.codecogs.com/svg.latex?\implies) |
| Jika dan hanya jika | `\iff` | ![](https://latex.codecogs.com/svg.latex?\iff) |

### _Format Teks dan Spasi_ ![amsmath](https://img.shields.io/badge/amsmath-package?style=flat-square&logo=hackthebox&logoColor=white&color=crimson)

| Nama | Perintah LaTeX | Output |
|------|----------------|--------|
| Teks biasa (dalam _math mode_) | `\mathrm{teks}` | ![](https://latex.codecogs.com/svg.latex?\mathrm{teks}) |
| Teks miring (dalam _math mode_) | `\mathit{teks}` | ![](https://latex.codecogs.com/svg.latex?\mathit{teks}) |
| Teks tebal (dalam _math mode_) | `\mathbf{teks}` | ![](https://latex.codecogs.com/svg.latex?\mathbf{teks}) |
| Kaligrafi | `\mathcal{ABC}` | ![](https://latex.codecogs.com/svg.latex?\mathcal{ABC}) |
| Blackboard bold | `\mathbb{R}` | ![](https://latex.codecogs.com/svg.latex?\mathbb{R}) |
| Spasi kecil | `\,` | <img alt="small-space" src="https://github.com/user-attachments/assets/8c27b998-6b9f-4226-87f7-6243c4ff6378" /> |
| Spasi sedang | `\:` | <img alt="single-space" src="https://github.com/user-attachments/assets/69b99d4d-240e-403e-9845-4ca9cc97695d" /> |
| Spasi besar | `\;` | <img alt="double-space" src="https://github.com/user-attachments/assets/2a7e6d27-95a5-4b59-abf4-bb01db629865" /> |
| Spasi besar empat | `\quad` | <img alt="quad-space" src="https://github.com/user-attachments/assets/3aed1947-0abd-459a-87a9-89553d9b0dc4" /> |
| Spasi negatif | `\!` | <img alt="neg-space" src="https://github.com/user-attachments/assets/e83845e0-dfd3-43cd-81ce-2e2c5d32d8b4" /> |

> [!NOTE]
> Saat menggunakan simbol koma `,` untuk memisahkan bilangan desimal, gunakanlah `{,}` agar tidak ada spasi tambahan setelah tanda koma.
>
> - Menulis `9,95\%` akan menghasilkan 9, 95%
> - Menulis `9{,}95\%` akan menghasilkan 9,95%

## Aturan Dasar: Tulisan _Italic_ Hanya untuk Variabel

Sesuatu yang nilainya berubah (variabel) ditulis miring, sedangkan sesuatu yang tetap (konstanta tertentu) atau teks keterangan ditulis tegak.

### _Variabel Ditulis Miring_

Semua huruf yang mewakili variabel atau besaran yang dapat berubah harus ditulis miring. LaTeX sudah melakukan ini secara otomatis.

```tex
Variabel matematika dengan huruf akan terlihat seperti $a, b, c, d, e, f, g, h, \ldots, z$.
\[
    a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z
\]
\[
    A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z
\]
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/121dbe88-439e-4d8f-a765-64371222b481" />
</p>

### _Konstanta dan Lambang yang Memiliki Nilai Tetap Ditulis Tegak_

Beberapa simbol matematika memiliki nilai tetap dan secara teknis bukan variabel, sehingga harus ditulis tegak. Beberapa contoh simbol yang dijadikan konstanta di antaranya:

Simbol | Keterangan | Perintah LaTeX Murni | Perintah dari _Template_
-------|------------|----------------------|-------------------------
![](https://latex.codecogs.com/svg.latex?\mathrm{e}) | Bilangan Euler | `\mathrm{e}` | `\upe`
![](https://latex.codecogs.com/svg.latex?\mathrm{i}) | Unit Imajiner | `\mathrm{i}` | `\upi`
π | Konstanta Pi | `\uppi` | 
![](https://latex.codecogs.com/svg.latex?\mathrm{R}) | Konstanta Gas | `\mathrm{R}` | `\upR`
![](https://latex.codecogs.com/svg.latex?\mathrm{G}) | Konstanta Gravitasi Universal | `\mathrm{G}` | `\upG`
![](https://latex.codecogs.com/svg.latex?\mathrm{e}) | Muatan Elementer | `\mathrm{e}` | `\upe`
![](https://latex.codecogs.com/svg.latex?\mathrm{c}) | Kecepatan Cahaya | `\mathrm{c}` | `\upc`
![](https://latex.codecogs.com/svg.latex?m_\mathrm{e}) | Massa Elektron | `_\mathrm{e}` | `_\upe`

> [!TIP]
> Untuk huruf lain, Anda dapat memakai:
> 
> - Perintah berawalan `up`, seperti `\upalpha`, `\upbeta`, `\upgamma`, `\updelta`, `\uppi`, dan lainnya.
> - Perintah `\mathrm`, misalnya `\mathrm{d}` untuk huruf d.
> - Pada _template_ ini, Anda bisa memakai kumpulan perintah huruf kecil tegak dari `\upa` hingga `\upz` dan perintah huruf besar tegak dari `\upA` hingga `\upZ`

### _Operator Ditulis Tegak_

Operator tidak boleh ditulis miring karena operator adalah instruksi operasi.

#### Aljabar Linear

Simbol | Keterangan | Perintah LaTeX Murni | Perintah dari _Template_
-------|------------|----------------------|-------------------------
![](https://latex.codecogs.com/svg.latex?\mathrm{adj}) | Adjoin Matriks | `\mathrm{adj}` | `\adj`
![](https://latex.codecogs.com/svg.latex?\mathrm{tr}) | _Trace_ Matriks | `\mathrm{tr}` | 
![](https://latex.codecogs.com/svg.latex?A^\mathrm{T}) | Transpos Matriks | `^\mathrm{T}` | `^\upt`
![](https://latex.codecogs.com/svg.latex?\det) | Determinan | `\det` | 

#### Statistik

Simbol | Keterangan | Perintah LaTeX Murni | Perintah dari _Template_
-------|------------|----------------------|-------------------------
![](https://latex.codecogs.com/svg.latex?\mathrm{E}) | Ekspektasi | `\mathrm{E}` | `\upE`
![](https://latex.codecogs.com/svg.latex?\mathrm{var}) atau ![](https://latex.codecogs.com/svg.latex?\mathrm{Var}) | Varians | `\mathrm{var}`/`\mathrm{Var}` | 
![](https://latex.codecogs.com/svg.latex?\mathrm{cov}) | Kovarians | `\mathrm{cov}` | 
![](https://latex.codecogs.com/svg.latex?\mathrm{P}) atau ![](https://latex.codecogs.com/svg.latex?\mathbb{P}) | Probabilitas | `\mathrm{P}`/`\mathbb{P}` | `\upP`

#### Kalkulus Lanjutan

Simbol | Keterangan | Perintah LaTeX Murni | Perintah dari _Template_
-------|------------|----------------------|-------------------------
![](https://latex.codecogs.com/svg.latex?\mathrm{d}) | Diferensial | `\mathrm{d}` | `\upd`/`\deriv`
![](https://latex.codecogs.com/svg.latex?\mathrm{Re}) atau ![](https://latex.codecogs.com/svg.latex?\Re) | Bagian _Real_ | `\mathrm{Re}`/`\Re` |
![](https://latex.codecogs.com/svg.latex?\mathrm{Im}) atau ![](https://latex.codecogs.com/svg.latex?\Im) | Bagian Imajiner | `\mathrm{Im}`/`\Im` |
![](https://latex.codecogs.com/svg.latex?\mathrm{Res}) | Residu | `\mathrm{Res}` | 

> [!TIP]
> Untuk huruf lain, Anda dapat memakai:
> 
> - Perintah berawalan `up`, seperti `\upalpha`, `\upbeta`, `\upgamma`, `\updelta`, `\uppi`, dan lainnya.
> - Perintah `\mathrm`, misalnya `\mathrm{d}` untuk huruf d.
> - Pada _template_ ini, Anda bisa memakai kumpulan perintah huruf kecil tegak dari `\upa` hingga `\upz` dan perintah huruf besar tegak dari `\upA` hingga `\upZ`

### _Unit/Satuan Pengukuran Ditulis Tegak_

Satuan harus ditulis tegak karena bukan variabel. Cara yang paling mudah adalah dengan menulis satuannya di dalam perintah `\text`.

- ![](https://latex.codecogs.com/svg.latex?\100\text{m}) ditulis dengan `10 \text{m}`
- ![](https://latex.codecogs.com/svg.latex?9{,}8\text{m/s}) ditulis dengan `9{,}8 \text{m/s}`
- Rp43 500 ditulis dengan `\text{Rp} 43\,500`
- ![](https://latex.codecogs.com/svg.latex?76^\circ\text{C}) ditulis dengan `76^\circ \text{C}`

### _Keterangan atau Teks Ditulis Tegak_

Keterangan juga harus ditulis tegak karena bukan variabel. Cara yang paling mudah adalah dengan menulis satuannya di dalam perintah `\text`.

- ![](https://latex.codecogs.com/svg.latex?E_\text{kin}) ditulis dengan `E_\text{kin}`
- ![](https://latex.codecogs.com/svg.latex?\text{Jarak}\times\text{Kecepatan}) ditulis dengan `\text{Jarak} \times \text{Kecepatan}`



<h1 align="center"><i>Equation</i></h1>
<img src="https://github.com/user-attachments/assets/e8ffe491-ae2f-4281-ba8e-3c7cf149024e" />

## _Inline Math_

_Inline math_ digunakan untuk memasukkan simbol atau rumus singkat di dalam paragraf agar tidak memutus aliran teks.

### _Inline Biasa_

_Inline_ biasa umumnya mengubah simbol (seperti integral, sigma penjumlahan, limit, atau pecahan) menjadi lebih kecil agar pas dengan tinggi baris teks. Untuk menulis _inline math_ biasa, gunakan `\( ... \)` (isilah `...` dengan perintah matematika LaTeX).

```latex
Matematika \(\int 6x + 2\, \mathrm{d}x\) dalam kalimat sebaris.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/6e9c50d5-d2b9-4d8a-8dfe-015f3e230f9a" />
</p>

```latex
Ini adalah contoh pecahan biasa \(\frac{1}{2}\) dalam kalimat. Ini adalah contoh pendekatan limit \(\lim_{x \to 2} 3x^2 + 2x + 1\). Ini adalah contoh integral \(\int 6x + 2\, \mathrm{d}x\). Ini adalah contoh notasi penjumlahan \(\sum^{3}_{i = 1} (2i - 1)\). Ini adalah paragraf biasa yang dapat Anda baca untuk membandingkan perubahan jarak barisannya. Penulisan matematika yang bijak di dalam paragraf adalah menggunakan mode \textit{inline}, sebab simbol-simbol besar akan diperkecil sehingga tidak menggeser jarak baris yang ada.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/7046e4bb-3346-4958-8895-84a575e49d92" />
</p>

### _Inline Displaystyle_

_Inline displaystyle_ akan memaksa simbol untuk tampil berukuran penuh seperti pada mode _display_, namun tetap berada di dalam baris teks (_inline_). Untuk menulis _inline math_ dengan _displaystyle_, tambahkan `\displaystyle` di bagian awal sehingga menjadi `\(\displaystyle ... \)` (isilah `...` dengan perintah matematika LaTeX).

```latex
Matematika \(\displaystyle \int 6x + 2\, \mathrm{d}x\) dalam kalimat sebaris.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/56a52521-ea5a-46fc-98bf-8d6aa839731b" />
</p>

> [!NOTE]
> _Inline math displaystyle_ hanya bagus untuk ditulis di kalimat pendek satu baris.

```latex
Ini adalah contoh pecahan biasa \(\displaystyle \frac{1}{2}\) dalam kalimat. Ini adalah contoh pendekatan limit \(\displaystyle \lim_{x \to 2} 3x^2 + 2x + 1\). Ini adalah contoh integral \(\displaystyle \int 6x + 2\, \mathrm{d}x\). Ini adalah contoh notasi penjumlahan \(\displaystyle \sum^{3}_{i = 1} (2i - 1)\). Ini adalah paragraf biasa yang dapat Anda baca untuk membandingkan perubahan jarak barisannya. Penulisan matematika yang bijak di dalam paragraf adalah menggunakan mode \textit{inline}, sebab simbol-simbol besar akan diperkecil sehingga tidak menggeser jarak baris yang ada.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/d1018f78-f69f-406a-bc87-71c4ea85af8b" />
</p>


## _Display Math_

_Display math_ akan meletakkan tulisan matematika di baris tersendiri dan berada di tengah halaman (_centered_).

### _Satu Baris_

#### Bernomor

Untuk menulis _display math_ satu baris bernomor, gunakan _environment_ `equation`. LaTeX akan memberikan nomor urut secara otomatis di sisi kanan. Nomor ini sangat berguna untuk melakukan referensi silang (_cross-reference_).

> **Format**
> ```tex
> \begin{equation}
>     ... \label{KATA_TUNJUK}
> \end{equation}
> ```
> 
> - Isilah `...` dengan perintah matematika LaTeX
> - Isilah `KATA_TUNJUK` dengan sebutan yang Anda inginkan untuk referensi silang. Umumnya berawalan `eq:` seperti `eq:nama` atau `eq:1`

```latex
\begin{equation}
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}  \label{eq:derivatif}
\end{equation}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/4c1f2c9e-ab6a-4f44-8040-d6d36025780d" />
</p>

Contoh perintah dalam _template_

```latex
Definisi turunan suatu fungsi \(y = f(x)\) dengan notasi Leibniz (yang mengindikasikan perubahan infinitesimal) dirumuskan sebagai:
\begin{equation}
    \frac{\deriv y}{\deriv x} = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}  \label{eq:derivatif-leibniz}
\end{equation}

Ada pula definisi turunan lain yang lebih dikenal. Definisi turunan suatu fungsi \(f(x)\) di titik \(x\) adalah:
\begin{equation}
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}  \label{eq:derivatif-standar}
\end{equation}

\autoref{eq:derivatif-leibniz} adalah rumus derivatif berdasarkan definisi, sedangkan \eqref{eq:derivatif-standar} adalah rumus derivatif yang lebih sederhana.
```

Contoh perintah LaTeX murni

```latex
Definisi turunan suatu fungsi \(y = f(x)\) dengan notasi Leibniz (yang mengindikasikan perubahan infinitesimal) dirumuskan sebagai:
\begin{equation}
    \frac{\mathrm{d} y}{\mathrm{d} x} = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}  \label{eq:derivatif-leibniz}
\end{equation}

Ada pula definisi turunan lain yang lebih dikenal. Definisi turunan suatu fungsi \(f(x)\) di titik \(x\) adalah:
\begin{equation}
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}  \label{derivatif-standar}
\end{equation}

\autoref{eq:derivatif-leibniz} adalah rumus derivatif berdasarkan definisi, sedangkan \eqref{eq:derivatif-standar} adalah rumus derivatif yang lebih sederhana.
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/4ed6b35d-401a-4137-a29b-359c27add06a" />
</p>

> [!IMPORTANT]
> Ada aturan dalam karya tulis ilmiah saat ingin merujuk/referensi silang matematika.
> 
> - Selalu rujuk dengan nomor dalam kurung seperti `(1)`, `(2)`, dan seterusnya
> - Jangan gunakan kata seperti `Persamaan 1`, `persamaan 1`, `pers. 1`, atau `Pers. 1`
> - Jika dirujuk di awal kalimat, gunakan kata seperti `Persamaan 1`, `Persamaan 2`, dan seterusnya
>
> Untuk memenuhi aturan di atas, silakan gunakan:
> 
> - Perintah `\eqref{...}` dalam kalimat untuk memunculkan `(1)`, `(2)`, `(3)`, ..., `(x)`
> - Perintah `\autoref{...}` hanya di awal kalimat untuk memunculkan `Persamaan 1`, `Persamaan 2`, `Persamaan 3`, ..., `Persamaan x`

#### Tidak Bernomor

Untuk menulis _display math_ satu baris tanpa nomor, gunakan `\[ ... \]` (isilah `...` dengan perintah matematika LaTeX). Ini adalah cara paling standar untuk menampilkan rumus yang tidak perlu dirujuk di bagian lain.

```latex
\[
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
\]
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/eee96be1-09d4-4d54-9aef-bb5b0e11bdf1" />
</p>

Contoh perintah dalam _template_

```latex
Definisi turunan suatu fungsi \(y = f(x)\) dengan notasi Leibniz (yang mengindikasikan perubahan infinitesimal) dirumuskan sebagai:
\[
    \frac{\deriv y}{\deriv x} = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}
\]

Ada pula definisi turunan lain yang lebih dikenal. Definisi turunan suatu fungsi \(f(x)\) di titik \(x\) adalah:
\[
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
\]
```

Contoh perintah LaTeX murni

```latex
Definisi turunan suatu fungsi \(y = f(x)\) dengan notasi Leibniz (yang mengindikasikan perubahan infinitesimal) dirumuskan sebagai:
\[
    \frac{\mathrm{d} y}{\mathrm{d} x} = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}
\]

Ada pula definisi turunan lain yang lebih dikenal. Definisi turunan suatu fungsi \(f(x)\) di titik \(x\) adalah:
\[
    f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
\]
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/eae11306-8b0c-4d85-b561-b681e6331ba0" />
</p>

### _Lebih dari Satu Baris_ ![amsmath](https://img.shields.io/badge/amsmath-package?style=flat-square&logo=hackthebox&logoColor=white&color=crimson)

#### Bernomor

Untuk menulis beberapa baris persamaan yang saling berhubungan (bernomor), gunakan _environment_ `align`. LaTeX akan memberikan nomor urut secara otomatis di sisi kanan. Nomor ini sangat berguna untuk melakukan referensi silang (_cross-reference_).

> **Format**
> ```tex
> \begin{align}
>     ... \label{KATA_TUNJUK} \\
>     ... \nonumber \\
>     ... 
> \end{align}
> ```
> 
> - Isilah `...` dengan perintah matematika LaTeX
> - Isilah `KATA_TUNJUK` dengan sebutan yang Anda inginkan untuk referensi silang. Umumnya berawalan `eq:` seperti `eq:nama` atau `eq:1`
> - Gunakan `\nonumber` untuk menghilangkan nomor di barisannya
> - Gunakan `&` untuk menentukan posisi perataan, biasanya di tanda sama dengan `&=`
> - Gunakan `\\` untuk membuat baris baru

```latex
Turunan pertama \(f(x) = 3x^2 + 5x − 7\) dapat ditentukan dengan:
\begin{align}
    f'(x) &= \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \nonumber \\
          &= \lim_{h \to 0} \frac{[3(x+h)^2 + 5(x+h) - 7] - [3x^2 + 5x - 7]}{h} \nonumber \\
          &= \lim_{h \to 0} \frac{[3(x^2 + 2xh + h^2) + 5x + 5h - 7] - [3x^2 + 5x - 7]}{h} \nonumber \\
          &= \lim_{h \to 0} \frac{[3x^2 + 6xh + 3h^2 + 5x + 5h - 7] - [3x^2 + 5x - 7]}{h} \nonumber \\
          &= \lim_{h \to 0} \frac{3x^2 + 6xh + 3h^2 + 5x + 5h - 7 - 3x^2 - 5x + 7}{h} \nonumber \\
          &= \lim_{h \to 0} \frac{6xh + 3h^2 + 5h}{h} \label{eq:1} \\
          &= \lim_{h \to 0} \frac{h(6x + 3h + 5)}{h} \nonumber \\
          &= \lim_{h \to 0} (6x + 3h + 5) \label{eq:2} \\
          &= 6x + 3(0) + 5 \nonumber \\
    f'(x) &= 6x + 5 \nonumber
\end{align}

\autoref{eq:1} diperoleh dengan membuang suku sama yang positif \& negatifnya berlawanan, yaitu \(3x^2\; -3x^2\), \(5x\; -5x\), \(-7\; +7\), kemudian \eqref{eq:2} diperoleh dengan membagi suku pembilang dengan \(h\). Mengingat \(\frac{h}{h} = 1\), hasilnya menjadi \(1(6x + 3h + 5)\)
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/f30ffa28-a55b-4a2a-accd-54c09bd793b4" />
</p>

> [!IMPORTANT]
> Ada aturan dalam karya tulis ilmiah saat ingin merujuk/referensi silang matematika.
> 
> - Selalu rujuk dengan nomor dalam kurung seperti `(1)`, `(2)`, dan seterusnya
> - Jangan gunakan kata seperti `Persamaan 1`, `persamaan 1`, `pers. 1`, atau `Pers. 1`
> - Jika dirujuk di awal kalimat, gunakan kata seperti `Persamaan 1`, `Persamaan 2`, dan seterusnya
>
> Untuk memenuhi aturan di atas, silakan gunakan:
> 
> - Perintah `\eqref{...}` dalam kalimat untuk memunculkan `(1)`, `(2)`, `(3)`, ..., `(x)`
> - Perintah `\autoref{...}` hanya di awal kalimat untuk memunculkan `Persamaan 1`, `Persamaan 2`, `Persamaan 3`, ..., `Persamaan x`

#### Tidak Bernomor

Untuk menulis beberapa baris persamaan yang tidak bernomor, gunakan _environment_ `align*`.

> **Format**
> ```latex
> \begin{align*}
>     ... \\
>     ... 
> \end{align*}
> ```
> 
> - Isilah `...` dengan perintah matematika LaTeX
> - Gunakan `&` untuk menentukan posisi perataan, biasanya di tanda sama dengan `&=`
> - Gunakan `\\` untuk membuat baris baru

```latex
Turunan pertama \(f(x) = 3x^2 + 5x − 7\) dapat ditentukan dengan:
\begin{align*}
    f'(x) &= \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \\
          &= \lim_{h \to 0} \frac{[3(x+h)^2 + 5(x+h) - 7] - [3x^2 + 5x - 7]}{h} \\
          &= \lim_{h \to 0} \frac{[3(x^2 + 2xh + h^2) + 5x + 5h - 7] - [3x^2 + 5x - 7]}{h} \\
          &= \lim_{h \to 0} \frac{[3x^2 + 6xh + 3h^2 + 5x + 5h - 7] - [3x^2 + 5x - 7]}{h} \\
          &= \lim_{h \to 0} \frac{3x^2 + 6xh + 3h^2 + 5x + 5h - 7 - 3x^2 - 5x + 7}{h} \\
          &= \lim_{h \to 0} \frac{6xh + 3h^2 + 5h}{h} \\
          &= \lim_{h \to 0} \frac{h(6x + 3h + 5)}{h} \\
          &= \lim_{h \to 0} (6x + 3h + 5) \\
          &= 6x + 3(0) + 5 \\
    f'(x) &= 6x + 5
\end{align*}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/39fa7d0f-bffe-491e-829c-fd383890456d" />
</p>



<h1 align="center">Definisi Matematika</h1>
<img src="https://github.com/user-attachments/assets/9c8fcbc1-d8c8-4930-984d-cebd3e2faf92" />

## Teorema (_Theorem_) ![amsthm](https://img.shields.io/badge/amsthm-package?style=flat-square&logo=hackthebox&logoColor=white&color=mediumvioletred)

Teorema adalah pernyataan matematika atau logika yang telah terbukti kebenarannya berdasarkan aksioma atau pernyataan yang telah terbukti sebelumnya. Ini biasanya merupakan hasil utama dalam sebuah makalah atau laporan.

Untuk menulis teorema, gunakan _environment_ `theorem`.

> **Format**
> ```latex
> \begin{theorem}
>     Isi pernyataan teorema di sini.
> \end{theorem}
> ```
> ```latex
> \begin{theorem}[Nama Teorema - Opsional]
>     Isi pernyataan teorema di sini.
> \end{theorem}
> ```

```latex
\begin{theorem}[Pythagoras]
    Pada sebuah segitiga siku-siku, kuadrat dari sisi miring sama dengan jumlah kuadrat dari sisi-sisi lainnya, yakni:
    \[ a^2 + b^2 = c^2 \]
\end{theorem}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/7706e517-6b09-41eb-b77e-52553fba7efe" />
</p>

## Lema (_Lemma_) ![amsthm](https://img.shields.io/badge/amsthm-package?style=flat-square&logo=hackthebox&logoColor=white&color=mediumvioletred)

Lema sering disebut sebagai "teorema pembantu". Ini adalah pernyataan benar yang digunakan sebagai batu loncatan atau alat bantu untuk membuktikan teorema yang lebih besar.

Untuk menulis lema, gunakan _environment_ `lemma`.

> **Format**
> ```latex
> \begin{lemma}
>     Isi pernyataan lema di sini.
> \end{lemma}
> ```

```latex
\begin{lemma}
    Jika \(n\) adalah bilangan bulat genap, maka \(n^2\) juga merupakan bilangan bulat genap.
\end{lemma}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/fbd28ae5-394b-46a1-8b8b-cdaab7b394b3" />
</p>

## Pembuktian (_Proof_) ![amsthm](https://img.shields.io/badge/amsthm-package?style=flat-square&logo=hackthebox&logoColor=white&color=mediumvioletred)

Pembuktian digunakan untuk menguraikan langkah-langkah yang menunjukkan mengapa suatu teorema atau lema bernilai benar. Salah satu ciri khasnya adalah adanya simbol kotak kecil (_QED symbol_) secara otomatis di akhir paragraf.

Untuk menulis pembuktian matematika, gunakan environment `proof`.

> **Format**
> ```latex
> \begin{proof}
>     Isi langkah-langkah pembuktian di sini.
> \end{proof}
> ```

```latex
\begin{proof}
    Misalkan \(n\) adalah bilangan genap, maka dapat ditulis \(n = 2k\) untuk suatu bilangan bulat \(k\). 
    Jika kedua ruas dikuadratkan, diperoleh:
    \[ n^2 = (2k)^2 = 4k^2 = 2(2k^2) \]
    Karena \(2k^2\) adalah bilangan bulat, maka terbukti bahwa \(n^2\) adalah bilangan genap.
\end{proof}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/468085cd-9a2e-48dd-845c-82db13faaad5" />
</p>

## Contoh ![amsthm](https://img.shields.io/badge/amsthm-package?style=flat-square&logo=hackthebox&logoColor=white&color=mediumvioletred)

Contoh matematika dapat digunakan untuk menunjukkan penerapan spesifik dari sebuah teori atau konsep agar pembaca lebih mudah memahami konteksnya. Untuk menulis contoh matematika, gunakan _environment_ `example`.

> **Format**
> ```latex
> \begin{example}
>     Isi contoh atau ilustrasi di sini.
> \end{example}
> ```

```latex
\begin{example}
    Tentukan panjang sisi miring segitiga siku-siku jika diketahui panjang sisi tegaknya adalah 3 cm dan 4 cm.
    Menggunakan Teorema Pythagoras:
    \[ c = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = 5 \text{ cm} \]
\end{example}
```

<p align="center">
<img width="70%" src="https://github.com/user-attachments/assets/9ef95cdc-f57b-4169-ad10-55c728a24824" />
</p>