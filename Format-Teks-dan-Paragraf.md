# Format Teks

## Format Teks Dasar

### Normal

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

### _Bold_ (Tebal)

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

### _Underline_ (Bergaris Bawah)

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


## Jenis _Font_

### _Serif_

### _Sans-Serif_

### _Monospace_


# Baris dan Paragraf

## Baris Baru (Penggal)

## Baris Baru (Melebar)

## Paragraf Baru


# Format Paragraf

## Normal

## Tidak Menjorok (_No Indent_)

## Menjorok Seluruhnya (_Full Indent_)

## Kutipan Satu Paragraf

## Kutipan Lebih dari Satu Paragraf

## Kutipan: _Blockquote_