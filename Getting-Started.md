Sebelum mulai menulis dokumen, Anda harus menentukan metode pengerjaan yang akan digunakan. Terdapat dua cara utama untuk menggunakan LaTeX: Metode _Online_ (_Cloud-Based_) atau Metode _Offline_ (_Local Installation_).

# Menentukan Metode Kompilasi

## ☁️ Metode _Online_ (Tanpa Instalasi)

Metode ini sangat disarankan bagi pemula karena tidak memerlukan ruang penyimpanan di komputer dan proses penyetelan yang rumit. Anda hanya memerlukan _web browser_ dan koneksi internet yang cukup stabil. Ada beberapa sarana yang dapat Anda pilih sesuai kebutuhan, di antaranya:

### [Overleaf](https://overleaf.com)

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/283ade7f-bee3-4abc-9226-24d2ba07eaa7" />
</P>

Overleaf merupakan layanan yang paling populer di dunia. Overleaf memiliki fitur kolaborasi _real-time_ untuk merevisi maupun menyaksikan perubahan dokumennya. 

> [!NOTE]
> Perlu diperhatikan bahwa akun gratisan memiliki batasan waktu kompilasi (_compile timeout_) sehingga dokumen yang sangat besar atau kompleks tidak bisa di-_compile_ karena terkena _compile timed out_.

### [Crixet](https://crixet.com)

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/9e6b2348-dcd4-492b-a954-7988eb38c75e" />
</p>

Crixet merupakan layanan alternatif yang sangat baik bagi pengguna yang membutuhkan waktu kompilasi lebih lama tanpa batasan ketat seperti pada versi gratis Overleaf. Mengingat tidak ada batasan waktu _compile_, proses kompilasinya tetap stabil untuk mengerjakan dokumen akademik besar.

> [!NOTE]
> Crixet masih dalam tahap beta.

### [Papeeria](https://papeeria.com)

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/f523c5aa-cbff-4216-a345-3d992e6b1ae7" />
</p>

Papeeria merupakan layanan alternatif yang memiliki keseimbangan antara kemudahan penggunaan dan fitur teknis yang lengkap. Layanan ini juga tidak ada batasan waktu kompilasi, sehingga cocok untuk mengerjakan dokumen akademik besar sekaligus menginginkan proses pengerjaan yang rapi.


## 🖨️ Metode _Offline_ (Instalasi Mandiri)

Metode ini cocok bagi Anda yang ingin mengerjakan dokumen secara _offline_ atau memiliki pegangan yang kuat atas privasi dokumen. Dalam metode instalasi mandiri, Anda perlu memasang dua komponen, yaitu Distribusi LaTeX (sebagai "mesin" pengolah) dan _Text/Code Editor_ (tempat Anda mengetik kode).

### Distribusi LaTeX

Distribusi LaTeX adalah paket lengkap yang berisi sistem _typesetting_ TeX, bahasa _markup_ LaTeX, dan komponen penunjangnya. Ada tiga distribusi LaTeX terkenal yang perlu Anda instal terlebih dulu, dapat dipilih antara:

#### [**MikTeX**](https://miktex.org/download)
![Windows Recommended](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&label=Direkomendasikan%20untuk&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

Instalasinya sangat mudah. Silakan klik tulisan MacTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

> [!NOTE]
> MikTeX juga dapat diinstal melalui _terminal_ dengan menjalankan perintah ini:
> 
> **Windows** `winget`
> 
> ```
> winget install MiKTeX.MiKTeX
> ```

#### [**TexLive**](https://https://www.tug.org/texlive/)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux Recommended](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=white&label=Direkomendasikan%20untuk&color=ffff00)

Instalasinya sangat mudah. Silakan klik tulisan TeXLive di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

> [!NOTE]
> TeXLive juga dapat diinstal melalui _terminal_ dengan menjalankan perintah ini:
> 
> **Debian** dan turunannya
> 
> ```
> sudo apt install texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended texlive-fonts-extra texlive-lang-other
> ```
>
> **Fedora**
> 
> ```
> sudo dnf install texlive-scheme-medium
> ```
>
> **Arch** dan turunannya
> 
> ```
> sudo pacman -S texlive-most texlive-latex-extra
> ```

#### [**MacTeX**](https://www.tug.org/mactex/mactex-download.html)
![Mac Recommended](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&label=Direkomendasikan%20untuk&color=333333)

Instalasinya sangat mudah. Silakan klik tulisan MacTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

### _Text/Code Editor_