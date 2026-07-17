Sebelum mulai menulis dokumen, Anda harus menentukan metode pengerjaan yang akan digunakan. Terdapat dua cara utama untuk menggunakan LaTeX: Metode _Online_ (_Cloud-Based_) atau Metode _Offline_ (_Local Installation_).

<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eac1c5e6-c48e-4ede-8ea9-68a8ed221a97" />
</picture>
Menentukan Metode Kompilasi
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

## Metode _Online_ (Tanpa Instalasi)

Metode ini sangat disarankan bagi pemula karena tidak memerlukan ruang penyimpanan di komputer dan proses penyetelan yang rumit. Anda hanya memerlukan _web browser_ dan koneksi internet yang cukup stabil. Ada beberapa sarana yang dapat Anda pilih sesuai kebutuhan, di antaranya:

### _[Overleaf](https://overleaf.com)_

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/283ade7f-bee3-4abc-9226-24d2ba07eaa7" />
</P>

Overleaf merupakan layanan yang paling populer di dunia. Overleaf memiliki fitur kolaborasi _real-time_ untuk merevisi maupun menyaksikan perubahan dokumennya. 

> [!NOTE]
> Perlu diperhatikan bahwa akun gratisan memiliki batasan waktu kompilasi (_compile timeout_) sehingga dokumen yang sangat besar atau kompleks tidak bisa di-_compile_ karena terkena _compile timed out_.

### _~[Crixet](https://crixet.com)~ Prism_

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/9e6b2348-dcd4-492b-a954-7988eb38c75e" />
</p>

~Crixet~ merupakan layanan alternatif yang sangat baik bagi pengguna yang membutuhkan waktu kompilasi lebih lama tanpa batasan yang terlalu mengekang seperti pada versi gratis Overleaf. Mengingat tidak ada batasan waktu _compile_, proses kompilasinya tetap stabil untuk mengerjakan dokumen akademik besar.

> [!NOTE]
> Crixet hanya dibahas di sini sebagai "histori" saja. Sekitar tanggal 19 Februari 2026, Crixet telah mengambil keputusan untuk bergabung dengan OpenAI, serta mengganti nama dari Crixet menjadi Prism. Anda dapat menilai sendiri mengenai keputusan ini _apakah ini bagus atau jelek_. Jangan gunakan ini jika Anda masih sayang dengan data dan ciri khas Anda.

### _[TeX Page](https://texpage.com)_

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/5e7acf43-5638-4598-b491-735fd0c5d36e" />
</p>

TeX Page merupakan layanan alternatif yang memiliki keseimbangan antara kemudahan penggunaan dan fitur teknis yang lengkap. Layanan ini juga memiliki batasan waktu kompilasi 30 detik, sehingga cukup untuk mengerjakan dokumen akademik besar.


## Metode _Offline_ (Instalasi Mandiri)

Metode ini cocok bagi Anda yang ingin mengerjakan dokumen secara _offline_ atau memiliki pegangan yang kuat atas privasi dokumen. Dalam metode instalasi mandiri, Anda perlu memasang dua komponen, yaitu Distribusi LaTeX (sebagai "mesin" pengolah) dan _Text/Code Editor_ (tempat Anda mengetik kode).

### _Distribusi LaTeX_

Distribusi LaTeX adalah paket lengkap yang berisi sistem _typesetting_ TeX, bahasa _markup_ LaTeX, dan komponen penunjangnya. Ada tiga distribusi LaTeX terkenal yang perlu Anda instal terlebih dulu, dapat dipilih antara:

#### [**MikTeX**](https://miktex.org/download)
![Windows Recommended](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&label=Direkomendasikan%20untuk&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

Distribusi MikTeX hanya memiliki versi dasar (_base_) sehingga ukurannya kecil, yang berarti Anda perlu menginstal _package_ LaTeX lain yang diperlukan. Instalasinya sangat mudah. Silakan klik tulisan MikTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

> [!TIP]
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

> [!TIP]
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

> [!TIP]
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

> [!TIP]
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

> [!TIP]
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


# Memperoleh _Template_

## Macam-macam _Template_

_Template_ versi 2 menyediakan _template_ sebagai berikut.

- **Artikel**. _Template_ untuk menyusun artikel biasa maupun artikel ilmiah.
- **Makalah**. _Template_ untuk menyusun makalah, sebagai makalah biasa atau makalah untuk penugasan.
- **Lembar Jawaban**. _Template_ yang berisi soal jawab dalam bentuk lembar jawaban (seperti artikel).
- **Buku Tugas**. _Template_ yang berisi soal jawab dalam bentuk seperti buku (ada halaman sampul dan seperti makalah).

> _Template_ versi 1 menyediakan _template_ sebagai berikut.
> 
> - **Artikel Ilmiah**. _Template_ untuk penyusunan karya tulis artikel ilmiah.
> - **Artikel**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) berbentuk artikel.
> - **Makalah**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) berbentuk makalah.
> - **Tugas Tutorial**. _Template_ untuk tugas tutorial (_online_, _webinar_, dll.) biasa.
> - **Diskusi Tutorial**. _Template_ untuk diskusi tutorial (_online_, _webinar_, dll.) mingguan.
> 
> Semua _template_ di atas memiliki tiga edisi sebagai berikut.
> 
> - **With Example**. _Template_ edisi ini memiliki isi/konten yang cukup banyak untuk memuat pameran (_showcase_) semua fitur, contoh pemakaian, dan contoh tampilannya. Edisi ini hanya disarankan untuk di-_compile_ dengan metode [menulis _offline_/_compile_ sendiri](#menentukan-metode-kompilasi) atau di-_compile_ memakai layanan _online_ selain Overleaf. Pilihlah versi ini jika Anda ingin membaca dan melihat-lihat contoh dokumennya terlebih dulu.
>
> > [!NOTE]
> > Jika edisi With Example digunakan di Overleaf, kemungkinan besar _template_ ini tidak bisa di-_compile_ karena terkena [_compile timed out_](https://www.overleaf.com/learn/how-to/Overleaf_plan_limits).
> 
> - **Rewritten Showcase**. _Template_ edisi ini memiliki isi/konten berupa contoh karya tulis yang ditulis kembali (_rewrite_) dengan _template_ ini. Edisi ini tidak dimasukkan ke dalam _Release_, melainkan hanya ditaruh di _compiler online_ supaya Anda dapat melihat contoh penulisannya secara mandiri. Namun untuk saat ini edisi ini sudah tidak ada lagi karena keputusan perubahan Crixet.
> 
> - **Simple**. _Template_ edisi ini hanya berisi satu paragraf _dummy_ di setiap bagian (kosongan). Edisi ini dapat digunakan di _compiler online_ seperti Overleaf, atau di-_compile_ sendiri secara _offline_. Pilihlah edisi ini jika Anda ingin memakai _template ini_ secara langsung.

## Men-_download Template_

Setelah membaca keterangan di atas, Anda dapat men-_download template_ ini dengan cara _download_ dari _source_ (men-_download_ dari _master/main_), cara selektif melalui _release_, atau pilih sendiri di bawah ini.

### _Dari Master dengan Update Berkelanjutan_

[![Clone Main sebagai Zip](https://img.shields.io/badge/Main-Clone_sebagai_Zip-303030?style=for-the-badge&logoColor=white&logo=git)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/archive/refs/heads/main.zip)
[![Download dari Release](https://img.shields.io/github/v/tag/yoelwep13578/Latex-Template-UnivTerbuka?style=for-the-badge&logo=github&label=Download%20dari%20Release&color=EF2D5E)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest)

> [!TIP]
> _Source template_ ini juga dapat di-_clone_ dengan menggunakan perintah Git.
> ```bash
> git clone https://github.com/yoelwep13578/Latex-Template-UnivTerbuka.git ~/Downloads/Latex-Template-UnivTerbuka
> ```

### _Dari Release_

#### _Template_ Versi 1

| Simple |
|--------|
| [![Artikel Biasa](https://img.shields.io/badge/Artikel_Biasa-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Artikel---Simple---v1.3.2.zip) [![Artikel Ilmiah](https://img.shields.io/badge/Artikel_Ilmiah-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Artikel.Ilmiah---Simple---v1.3.2.zip) [![Makalah](https://img.shields.io/badge/Makalah-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Makalah---Simple---v1.3.2.zip) [![Lembar Jawaban Diskusi](https://img.shields.io/badge/Lembar_Jawaban_Diskusi_Tutorial-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Diskusi.Tutorial---Simple---v1.3.2.zip) [![Buku Jawaban Tugas](https://img.shields.io/badge/Buku_Jawaban_Tugas_Tutorial-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Tugas.Tutorial---Simple---v1.3.2.zip) |

| With Example |
|--------------|
| [![Artikel Biasa](https://img.shields.io/badge/Artikel_Biasa-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Artikel---With.Example---v1.3.2.zip) [![Artikel Ilmiah](https://img.shields.io/badge/Artikel_Ilmiah-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Artikel.Ilmiah---With.Example---v1.3.2.zip) [![Makalah](https://img.shields.io/badge/Makalah-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Makalah---With.Example---v1.3.2.zip) [![Lembar Jawaban Diskusi](https://img.shields.io/badge/Lembar_Jawaban_Diskusi_Tutorial-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Diskusi.Tutorial---With.Example---v1.3.2.zip) [![Buku Jawaban Tugas](https://img.shields.io/badge/Buku_Jawaban_Tugas_Tutorial-303030?style=for-the-badge&logoColor=white&logo=GoogleDocs)](https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/releases/latest/download/Template.Tugas.Tutorial---With.Example---v1.3.2.zip) |



<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eac1c5e6-c48e-4ede-8ea9-68a8ed221a97" />
</picture>
Menyiapkan <i>Template</i>
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

Setelah Anda men-_download template_ ini, Anda perlu mengatur penempatan _folder_ agar rapi dan mudah dijangkau. LaTeX sebenarnya berbentuk dari banyak _file_ dan _folder_ sehingga harus diperlakukan dan disimpan selayaknya _folder_ proyek.

Ibaratnya, jika Anda menyusun dokumen menggunakan _word processor_, biasanya akan disimpan sebagai satu _file_ seperti struktur ini:

```
Dokumen Kuliah
├── Diskusi Sesi 1 - STSI9999.docx
├── Diskusi Sesi 2 - STSI9999.odt
├── Diskusi Sesi 3 - STSI9999.docx
├── Tugas 1 - STSI9999.odt
├── Diskusi Sesi 4 - STSI9999.docx
└── ...
```

Sedangkan jika Anda menyusun dokumen menggunakan LaTeX, Anda perlu menyimpannya sebagai _folder_ proyek seperti ini:

```
Dokumen Kuliah
├── 🗁 Diskusi Sesi 1 - STSI9999
│   ├── 🗁 image
│   ├── 🗁 pdf
│   ├── 🗁 preset
│   ├── 🗁 section
│   ├── main.tex
│   ├── variable.tex
│   └── reference.bib
├── 🗁 Diskusi Sesi 2 - STSI9999
│   ├── 🗁 image
│   ├── 🗁 pdf
│   ├── 🗁 preset
│   ├── 🗁 section
│   ├── main.tex
│   ├── variable.tex
│   └── reference.bib
├── 🗁 Diskusi Sesi 3 - STSI9999
│   ├── 🗁 image
│   ├── 🗁 pdf
│   ├── 🗁 preset
│   ├── 🗁 section
│   ├── main.tex
│   ├── variable.tex
│   └── reference.bib
├── 🗁 Tugas 1 - STSI9999
│   ├── 🗁 image
│   ├── 🗁 pdf
│   ├── 🗁 preset
│   ├── 🗁 section
│   ├── main.tex
│   ├── variable.tex
│   └── reference.bib
└── 🗁 Diskusi 4 - STSI9999
    ├── 🗁 image
    ├── 🗁 pdf
    ├── 🗁 preset
    ├── 🗁 section
    ├── main.tex
    ├── variable.tex
    └── reference.bib
```

## Dari _Source Master/Main_ (_Zip Main_ atau _Clone Git_)

Jika Anda men-_download_ dari _source master/main_ atau melakukan _clone_ dengan Git, Anda memiliki semua jenis _template_ dan semua edisi dari tiap jenis _template_-nya, yang dapat digambarkan seperti struktur ini:

```
Latex-Template-UnivTerbuka
├── README.md
├── Template Artikel
│   ├── Rewritten Showcase
│   │   ├── image
│   │   ├── Informasi Karya Tulis.txt
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   ├── Simple
│   │   ├── image
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   └── With Example
│       ├── image
│       ├── main.tex
│       ├── pdf
│       ├── preset
│       ├── reference.bib
│       ├── section
│       └── variable.tex
├── Template Artikel Ilmiah
│   ├── Rewritten Showcase
│   │   ├── Kapabilitas Proses Kinerja Layanan Mal Pelayanan Publik Kota Bogor
│   │   └── Metode Klasifikasi Jaringan Syaraf Tiruan Backpropagation Pada Mahasiswa Statistika Universitas Terbuka
│   ├── Simple
│   │   ├── image
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   └── With Example
│       ├── image
│       ├── main.tex
│       ├── pdf
│       ├── preset
│       ├── reference.bib
│       ├── section
│       └── variable.tex
├── Template Diskusi Tuton
│   ├── Rewritten Showcase
│   │   ├── image
│   │   ├── Informasi Karya Tulis.txt
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   ├── Simple
│   │   ├── image
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   └── With Example
│       ├── image
│       ├── main.tex
│       ├── pdf
│       ├── preset
│       ├── reference.bib
│       ├── section
│       └── variable.tex
├── Template Makalah
│   ├── Rewritten Showcase
│   │   ├── image
│   │   ├── Informasi Karya Tulis.txt
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   ├── Simple
│   │   ├── image
│   │   ├── main.tex
│   │   ├── pdf
│   │   ├── preset
│   │   ├── reference.bib
│   │   ├── section
│   │   └── variable.tex
│   └── With Example
│       ├── image
│       ├── main.tex
│       ├── pdf
│       ├── preset
│       ├── reference.bib
│       ├── section
│       └── variable.tex
└── Template Tugas Tuton
    ├── Rewritten Showcase
    │   ├── image
    │   ├── Informasi Karya Tulis.txt
    │   ├── main.tex
    │   ├── pdf
    │   ├── preset
    │   ├── reference.bib
    │   ├── section
    │   └── variable.tex
    ├── Simple
    │   ├── image
    │   ├── main.pdf
    │   ├── main.tex
    │   ├── pdf
    │   ├── preset
    │   ├── reference.bib
    │   ├── section
    │   └── variable.tex
    └── With Example
        ├── image
        ├── main.tex
        ├── pdf
        ├── preset
        ├── reference.bib
        ├── section
        └── variable.tex
```

Pada direktori _master_ seperti ini, _folder template_ memiliki _sub-folder_ ketiga edisi yang telah disebutkan sebelumnya, sehingga Anda harus memilih _template_ dengan _sub-folder_ yang ada.

> **Contoh 1**:
> Misalnya _template_ Tugas Tutorial edisi Simple, maka pilihlah _folder_ `Simple` yang ada di dalam _folder_ `Template Tugas Tutorial`. Anda akan mendapatkannya seperti struktur ini:
> 
> ```
> Template Tugas Tutorial
> └── Simple
>     ├── image
>     ├── main.tex
>     ├── pdf
>     ├── preset
>     ├── reference.bib
>     ├── section
>     └── variable.tex
> ```
> 
> **Contoh 2**:
> Misalnya _template_ Makalah edisi With Example, maka pilihlah _folder_ `With Example` yang ada di dalam _folder_ `Template Makalah`. Anda akan mendapatkannya seperti struktur ini:
> 
> ```
> Template Makalah
> └── With Example
>     ├── image
>     ├── main.tex
>     ├── pdf
>     ├── preset
>     ├── reference.bib
>     ├── section
>     └── variable.tex
> ```

Silakan ekstrak/salin _folder_ tersebut ke direktori dokumen yang biasanya Anda tempati, kemudian gantilah nama _folder_ yang baru saja diekstrak/disalin sesuai dengan keinginan Anda.

<img src="https://github.com/user-attachments/assets/7c6959f8-9593-4fab-bbf8-926575044ebb" />

> [!TIP]
> Anda juga boleh mengganti nama _file_ `main.tex` dengan nama yang sama seperti keinginan Anda sehingga hasil _compile_-nya ikut memiliki nama yang sama (bukan `main.pdf`).
> 
> 
> <img src="https://github.com/user-attachments/assets/a5bfcbb8-8a04-4d80-8d5b-fb74414abe2d" />

## Dari Pilihan Sendiri (_Release_)

_Template_ yang Anda _download_ dengan pilihan sendiri hanya memiliki satu _folder_ utama yang berisi _template_ ini.

> **Contoh 1**:
> Misalnya _template_ Tugas Tutorial edisi With Example, maka isinya seperti ini:
> 
> ```
> Template.Tugas.Tutorial---Simple---vx.x.x.zip
> └── Template.Tugas.Tutorial---Simple---vx.x.x
>     ├── image
>     ├── main.tex
>     ├── pdf
>     ├── preset
>     ├── reference.bib
>     ├── section
>     └── variable.tex
> ```
> 
> **Contoh 2**:
> Misalnya _template_ Makalah edisi With Example, maka isinya seperti ini:
> 
> ```
> Template.Makalah---With.Example---vx.x.x.zip
> └── Template.Makalah---With.Example---vx.x.x
>     ├── image
>     ├── main.tex
>     ├── pdf
>     ├── preset
>     ├── reference.bib
>     ├── section
>     └── variable.tex
> ```

Silakan ekstrak/salin _folder_ tersebut ke direktori dokumen yang biasanya Anda tempati, kemudian gantilah nama _folder_ yang baru saja diekstrak/disalin sesuai dengan keinginan Anda.

<img src="https://github.com/user-attachments/assets/215b61c2-33c0-4abc-9177-e5535d87e0ab" />

> [!TIP]
> Anda juga boleh mengganti nama _file_ `main.tex` dengan nama yang sama seperti keinginan Anda sehingga hasil _compile_-nya ikut memiliki nama yang sama (bukan `main.pdf`).
> 
> <img src="https://github.com/user-attachments/assets/a5bfcbb8-8a04-4d80-8d5b-fb74414abe2d" />



<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eac1c5e6-c48e-4ede-8ea9-68a8ed221a97" />
</picture>
Menyiapkan <i>Template</i> ke <i>LaTeX Editor</i>
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

Setelah Anda memperoleh _template_ ini dan telah ditempatkan di direktori yang mudah dijangkau, sekarang Anda siapkan _template_-nya ke _LaTeX editor_ agar bisa digunakan untuk menulis dokumen seperti yang Anda inginkan. Proses penyiapan ini dibagi menjadi dua jenis, yaitu untuk [metode _compile_ lewat layanan _online_](#%EF%B8%8F-metode-online-tanpa-instalasi) dan [metode _compile offline_/mandiri](#%EF%B8%8F-metode-offline-instalasi-mandiri) dengan seperangkat keperluan yang telah Anda instal.

## Metode _Online_

Layanan LaTeX _online_ yang dibahas di sini hanyalah Overleaf dan TeX Page.

### Overleaf

Untuk memakai Overleaf, Anda perlu memiliki akun/mendaftarkan akunnya terlebih dulu. Silakan kunjungi https://overleaf.com lalu _signin/login_ dengan menggunakan _e-mail_, akun Google, ORCID, atau bahkan dengan akun _e-campus_ Universitas Terbuka.

> [!NOTE]
> Disarankan _signup/login_ dengan akun biasa. Memakai akun mahasiswa (_e-campus_) tidak mendapatkan keunggulan yang berbeda jauh dengan akun standar gratisan, terutama masalah _compile time out_.

Buatlah proyek baru dengan mengeklik _**New Project**_ ⟶ _**Blank Project**_. Setelah membuat proyek baru, Anda akan mendapatkan tampilan _editor_ seperti ini:

<img src="https://github.com/user-attachments/assets/a90e89b3-d4ba-4ffd-9589-dc25b593cae4" />

Selanjutnya, Anda dapat meng-_upload_ semua _file_ yang ada di dalam _folder template_ komputer Anda ke proyek di Overleaf. Cara yang paling asik adalah dengan memilih semua _file_ dan _folder_ tersebut lalu _drag-n-drop_ ke Overleaf (di _sidebar_ kiri).

<img src="https://github.com/user-attachments/assets/eb735908-6890-4cf2-bdbf-43cfff8cb8fe" />

> [!NOTE]
> Jika ditanyai pertanyaan seperti _main.tex exist_ yang meminta untuk di-_overwrite_, pilihlah _overwrite_ (timpa _file_).

Umumnya mesin bawaan yang dipilih adalah `PDFTeX` atau `PDFLaTeX`. Overleaf tidak dapat mengganti ke `LuaLaTeX` secara otomatis meski sudah dilengkapi _magic comment_ `!TeX program = lualatex`. Anda perlu mengganti mesin _compiler_-nya ke `LuaLaTeX` dengan mengeklik _**icon gear**_ di pojok kanan bawah (_settings_) ⟶ _**Compiler**_ ⟶ pada bagian _Compiler_, gantilah menjadi `LuaLaTeX`.

<img src="https://github.com/user-attachments/assets/12e1a385-d0cd-49de-8863-26c6954128a7" />

Anda dapat menutup _window settings_ tersebut, lalu cobalah untuk meng-_compile template_ ini dengan mengeklik tombol _**Compile**_ atau _**Recompile**_. Namun, kembali lagi ke awal pembahasan---jika Anda memakai akun gratisan, jangan kaget bila hasilnya _compile timed out_ seperti ini:

<img src="https://github.com/user-attachments/assets/16503945-2c0d-4704-a5f8-ade8fd38bc43" />

Jika sudah begini, berarti Anda perlu beralih ke alternatif lain, baik memakai layanan selain Overleaf maupun meng-_compile_-nya sendiri secara _offline_.


### ~Crixet~

~Anda dapat mencoba menggunakan Crixet secara langsung tanpa perlu _sign up/login_, tapi lebih baik _sign up/login_ jika Anda ingin menyimpan dokumen LaTeX di sana dalam waktu yang lama. Silakan kunjungi https://app.crixet.com, kemudian buatlah proyek baru dengan mengeklik _**Start from Scratch**_ atau _**+ New**_. _Editor_ akan tampil seperti ini.~

<img src="https://github.com/user-attachments/assets/b6788ff5-a7b9-4f44-913b-e0731f610356" />

> [!TIP]
> ~Untuk mengganti nama proyek, klik tulisan _**New Project**_ di sebelah kiri atas ⟶ _**Rename**_ ⟶ lalu ganti namanya sesuai keinginan Anda~

~Selanjutnya, hapuslah _file_ `main.tex` yang ada di Crixet (klik kanan di _file_ `main.tex` ⟶ _**Delete**_), kemudian _upload_ semua _file_ dalam _folder template_ yang Anda miliki ke Crixet dengan cara _drag-n-drop_ menuju _sidebar_ kiri.~

<img src="https://github.com/user-attachments/assets/1aa21bdc-4469-4056-af76-51e91af62814" />

~Setelahnya, silakan coba _compile_ dokumennya dengan mengeklik tombol _**Compile/Recompile**_. Anda tidak perlu mengganti mesin _compiler_ secara manual karena Crixet dapat mengganti ke `LuaLaTeX` secara otomatis melalui _magic comment_ `!TeX program = lualatex`~

<img src="https://github.com/user-attachments/assets/9a3a0cd3-7941-47d7-9853-9d20950da243" />


### TeX Page

Untuk memakai layanan TeX Page, Anda perlu _sign up/login_ terlebih dulu. Silakan kunjungi https://texpage.com lalu _sign in/login_ dengan _e-mail_, akun Google, akun Facebook, atau dengan akun VK. Setelah Anda _sign up/login_, buatlah proyek baru dengan mengeklik tombol **+ _New_** di pojok kiri atas ⟶ _**Blank Project**_ ⟶ berikan nama proyeknya sesuai keinginan Anda. Bukalah proyek yang baru saja dibuat, lalu Anda akan melihat tampilan _editor_ seperti ini.

<img src="https://github.com/user-attachments/assets/9858297c-ece1-4f0f-881c-b80f5bd32b00" />

Selanjutnya, Anda perlu meng-_upload template_-nya ke TeX Page. Silakan klik **_icon upload_** <u>🢁</u> (di _sidebar_ kiri bagian atas) lalu _upload_ semua _file_ dan _folder_ di dalam _folder template_ yang Anda miliki di komputer ke TeX Page dengan _drag-n-drop_ ke kotak _drop_.

<img src="https://github.com/user-attachments/assets/d61776ba-406e-42e8-bbfb-3bee55a120f9" />

> [!NOTE]
> Pada _file_ `main.tex` akan ada keterangan _This file already exist!_ Jika ini terjadi, cukup klik tombol _**Overwrite**_ (timpa _file_)

Umumnya mesin bawaan yang dipilih adalah `PDFTeX` atau `PDFLaTeX`. TeX Page tidak dapat mengganti ke `LuaLaTeX` secara otomatis meski sudah dilengkapi _magic comment_ `!TeX program = lualatex`. Anda perlu mengganti mesin _compiler_-nya ke `LuaLaTeX` dengan mengeklik _**Settings**_ ⟶ pada bagian _Compiler_, gantilah menjadi `LuaLaTeX`.

<img src="https://github.com/user-attachments/assets/a4dc8fd9-1ee5-4838-aa91-99cefdc432e3" />

Sekarang tutuplah _sidebar Settings_ dan coba _compile_ dokumennya dengan mengeklik tombol _**Compile**_.

<img alt="image" src="https://github.com/user-attachments/assets/f68ab3ea-7569-40d4-aa9a-21bdfb227cfe" />


## Metode _Offiline_

> [!IMPORTANT]
> Pastikan Anda telah menginstal [distribusi LaTeX](#distribusi-latex). Dokumen LaTeX tidak dapat di-_compile_ tanpa distribusi LaTeX.

### TeX Studio

TeX Studio umumnya sudah memiliki setelan bawaan agar proses _build/compile_ berurutan menjadi: pdfLaTeX/xeLaTeX/LuaLaTeX ⟶ BibTeX ⟶ pdfLaTeX/xeLaTeX/LuaLaTeX (2 kali) ⟶ _PDF Viewer_. Anda juga tidak perlu mengganti _compiler_ ke `lualatex` karena TeX Studio dapat membaca _magic comment_ `!TeX program = lualatex`.

Bukalah _folder template_ yang Anda miliki, lalu pilih _file_ `main.tex` (atau _file_ utama yang telah Anda ganti namanya) dan _drag-n-drop_ ke TeX Maker (di _sidebar_ kiri).

<img src="https://github.com/user-attachments/assets/429a91e5-550e-47a4-8214-f99f01e9b5b8" />

Setelahnya, Anda bisa coba _compile_ dokumennya dengan menekan `F5` di _keyboard_ atau mengeklik simbol ⏩ berwarna hijau.

> [!NOTE]
> Jika PDF-nya tidak tampil di bagian sebelah kanan, Anda perlu me-_reload/refresh PDF viewer_ dengan mengeklik _**simbol kertas**_ (di sebelah kanan dari simbol kotak merah).

<img src="https://github.com/user-attachments/assets/8016f641-3298-4ca1-9375-999d826415aa" />

### TeX Maker

TeX Maker perlu disetel terlebih dahulu agar:
- Mesin _compiler_ memakai `LuaLaTeX`
- Proses _build/compile_ berurutan menjadi: LuaLaTeX ⟶ BibTeX ⟶ LuaLaTeX (2 kali) ⟶ _PDF Viewer_

Untuk menyetelnya, bukalah TeX Maker dan ikuti beberapa langkah berikut:
1. Buka _Configurator_ dengan memilih salah satu cara ini:
   - Cara 1: Pada bagian _menu bar_, klik _**Options**_ ⟶ _**Configure Texmaker**_
   - Cara 2: Tekan `CTRL`+`,` (Koma) di _keyboard_
2. Di sebelah kiri, pilih _**QuickBuild**_
3. Pada bagian _Quick Build Commands_, pilihlah _**User**_
4. Buatkan urutan proses _compile_-nya dengan memilih salah satu cara ini:
   - Cara 1: Salin dan _paste_ perintah di bawah ini.
     ```
     lualatex -interaction=nonstopmode %.tex|bibtex %.aux|lualatex -interaction=nonstopmode %.tex|lualatex -interaction=nonstopmode %.tex
     ```
     
     <img width="600" src="https://github.com/user-attachments/assets/1530c14e-9329-4a89-9465-af71d8439fa5" />

    - Cara 2: Klik tombol _**Wizard**_ pada pilihan _User_, lalu tambahkan prosesnya satu-satu, mulai dari LuaLaTeX, BibTeX, LuaLaTeX, LuaLaTeX, dan PDF Viewer.

      
      <img width="520" src="https://github.com/user-attachments/assets/39818c16-e623-435f-b21d-b621a2049bb7" />

      Setelahnya, klik **OK**

5. Penyetelan selesai, silakan klik **OK** untuk menyimpan setelannya.

> Karena setelan ini tersimpan, Anda tidak perlu menyetelnya lagi saat mengerjakan dokumen lain.

Bukalah _folder template_ yang Anda miliki, lalu pilih _file_ `main.tex` (atau _file_ utama yang telah Anda ganti namanya) dan _drag-n-drop_ ke TeX Maker (di _sidebar_ kiri).

<img src="https://github.com/user-attachments/assets/3552c282-fe7f-459d-ad70-99eb28295c8d" />

Setelahnya, Anda bisa coba _compile_ dokumennya dengan menekan `F1` di _keyboard_ atau mengeklik _**Tools**_ ⟶ _**Quick Build**_. 

> [!NOTE]
> Jika PDF-nya tidak tampil di bagian sebelah kanan, Anda perlu me-_reload/refresh PDF viewer_ dengan salah satu cara ini.
> - Menekan `F7` di _keyboard_ (_View PDF_)
> - Di bagian _menubar_, klik **_Tools_** ⟶ _**View PDF**_.
> - Di bagian _toolbar_ atas, klik ▶ di dekat tulisan _View PDF_.

<img alt="image" src="https://github.com/user-attachments/assets/b8cf30de-2205-4657-919c-17d3cde79d0f" />

---

Sampai sini, silakan ketahui hal-hal dasar LaTeX dengan membaca di Wiki halaman selanjutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Pengenalan-LaTeX">
<img alt="Static Badge" src="https://img.shields.io/badge/Pengenalan%20LaTeX-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>