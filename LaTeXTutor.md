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