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

Distribusi MikTeX hanya memiliki versi dasar (_base_) sehingga ukurannya kecil, yang berarti Anda perlu menginstal _package_ LaTeX lain yang diperlukan. Instalasinya sangat mudah. Silakan klik tulisan MikTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

> [!NOTE]
> MikTeX juga dapat diinstal melalui _terminal_ dengan menjalankan perintah ini:
> 
> **Windows** `winget`
> 
> ```
> winget install MiKTeX.MiKTeX
> ```

Setelah instalasi MikTeX selesai, silakan instal beberapa _package_ tambahan dengan cara berikut:

1. Buka aplikasi MikTeX Console (ada di _start menu_)
2. Pada halaman _sidebar Overview_, pilih **_Switch to administrator mode_**
3. Pilih _Settings_ di _sidebar_ kiri, lalu pilih _tab General_
4. Pada bagian _"you can choose whether missing packages are to be installed on-the-fly"_, pilih/ganti pilihannya menjadi **_Always install missing packages on-the-fly_**

Setelah mengubah setelan tersebut, MikTeX langsung menginstal _package_ yang diperlukan oleh _template_ ini saat Anda memakainya.

#### [**TexLive**](https://https://www.tug.org/texlive/)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux Recommended](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=white&label=Direkomendasikan%20untuk&color=ffff00)

Distribusi TeXLive memiliki versi yang beragam, dimulai dari versi dasar (_base_) hingga versi _full_. Instalasinya sangat mudah. Silakan klik tulisan TeXLive di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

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

Distribusi MacTeX sama saja seperti TeXLive. Instalasinya sangat mudah. Silakan klik tulisan MacTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

### _Text/Code Editor_

_Text/Code Editor_ adalah alat yang akan Anda gunakan untuk menulis dokumen dengan menggunakan kode & bahasa TeX/LaTeX. Alat ini umumnya memiliki fitur seperti _auto-completion_ untuk memudahkan penulisan kode, penggantian mesin (antara `pdftlatex`, `xelatex`, `lualatex`), pembantu dan penyetel kompilasi, dan sebagainya. Sekiranya ada tiga LaTeX _Editor_ yang dapat Anda pilih, di antaranya sebagai berikut.

#### [TeX Studio](https://www.texstudio.org/#download)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

TeX Studio dikenal sebagai alat bantu penulisan LaTeX yang memiliki banyak fitur untuk memudahkan penulisan kode LaTeX dan memberi kenyamanan sebisa mungkin. TeX Studio merupakan hasil pemisahan/salin yang lebih diunggulkan dari TeX Maker.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/2f4b2151-defd-4cd9-8fb2-0269990344fe" />
</p>

Jika tertarik, Anda dapat menginstal Tex Studio dengan mengeklik tulisan TeX Studio untuk diarahkan ke pengunduhan, kemudian _download_ dan jalankan untuk melakukan proses instalasi seperti biasanya.

> [!NOTE]
> Anda dapat menginstalnya melalui terminal dengan menjalankan perintah berikut.
> 
> **Windows**
> ```
> winget install -e --id TeXstudio.TeXstudio
> ```
>
> **Debian** dan turunannya
> ```
> sudo apt install texstudio
> ```
>
> **Fedora**
> ```
> sudo dnf install texstudio
> ```
> 
> **Arch** dan turunannya
> ```
> sudo pacman -Sy texstudio
> ```


#### [TeX Maker](https://www.xm1math.net/texmaker/download.html)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

Sebelumnya, TeX Studio merupakan pemisahan/salinan dari TeX Maker---TeX Maker adalah _editor_ yang _original_ dan telah dibuat sejak tahun 2003. TeX Maker dikenal sebagai alat bantu yang umum direkomendasikan kepada orang-orang (pemula) yang masih belajar LaTeX. TeX Maker dan TeX Studio sekiranya memiliki fitur yang mirip.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/15dcfa32-358f-421e-8be4-8ce678eb028c" />
</p>

Jika tertarik, Anda dapat menginstal alat ini dengan mengeklik tulisan Tex Maker di atas untuk diarahkan menuju pengunduhan, kemudian _download_ dan jalankan untuk memulai proses instalasi seperti biasa.

> [!NOTE]
> Anda dapat menginstalnya melalui terminal dengan menjalankan perintah berikut.
> 
> **Windows**
> ```
> winget install -e --id Texmaker.Texmaker
> ```
>
> **Debian** dan turunannya
> ```
> sudo apt install texmaker
> ```
>
> **Fedora**
> ```
> sudo dnf install texmaker
> ```
> 
> **Arch** dan turunannya
> ```
> sudo pacman -Sy texmaker
> ```

#### [VS Code/yang Serupa + _Extension_ LaTeX Workshop](https://code.visualstudio.com/download)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

VS Code (Visual Studio Code) umumnya dipakai oleh kalangan _coder_, _programmer_, dan _developer_ sebagai alat bantu pengembangan _webapp_, aplikasi, dan lainnya. Selain VS Code, ada juga _editor_ serupa seperti Visual Studio dan VS Codium. Alat ini dapat difungsikan untuk _ngoding_ LaTeX dengan dipasangi _extension_ LaTeX Workshop.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/e3c5bbf3-1c38-4d05-b440-a239b8630cc7" />
</p>

Jika Anda tertarik, Anda dapat mengeklik tulisan VS Code di atas untuk diarahkan ke pengunduhan VS Code, setelah di-_download_, jalankan dan mulai proses instalasi seperti biasa.

> [!NOTE]
> Anda dapat menginstalnya melalui terminal dengan menjalankan perintah berikut.
> 
> **Windows**
> ```
> winget install Microsoft.VisualStudioCode
> ```
>
> **Basis Linux** via `flatpak`
> ```
> flatpak install flathub com.visualstudio.code
> ```
> 
> **Arch** dan turunannya --- Tersedia VS Code edisi OSS dan edisi Microsoft
> ```bash
> # Code OSS
> sudo pacman -Sy code
> ```
>
> ```bash
> # VS Code by Microsoft
> yay -Sy visual-studio-code-bin
> ```

Setelah VS Code terinstal, silakan pasang _extension_ LaTeX Workspace.

> [!NOTE]
> VS Code dan sejenisnya merupakan _editor_ berbasis _web_ serta menjalankan _Language Server Protocol_ sebagai penunjang _auto-complete_-nya. Memakai VS Code untuk menulis dokumen LaTeX mungkin terasa _overkill_ karena alat ini memiliki banyak fitur (di luar kebutuhan LaTeX) dan memerlukan _resource_ komputer yang agak besar.


# Men-_download Template_

Repositori ini menyediakan beberapa _template_ sebagai berikut.

- **Artikel Ilmiah**. _Template_ untuk penyusunan karya tulis artikel ilmiah
- **Artikel**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) berbentuk artikel
- **Makalah**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) berbentuk makalah
- **Tugas Tutorial**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) biasa
- **Diskusi Tutorial**. _Template_ untuk diskusi tutorial (_online_, _webinar_, dll.) mingguan

# Menyiapkan _Template_