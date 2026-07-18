Sebelum mulai menulis dokumen, Anda harus menentukan metode pengerjaan yang akan digunakan. Terdapat dua cara utama untuk menggunakan LaTeX: Metode _Online_ (_Cloud-Based_) atau Metode _Offline_ (_Local Installation_).

<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/c64ff792-0b25-40e0-bd22-fb418434a8ca" />
</picture>
Menentukan Metode Kompilasi
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

## Metode _Online_ (Tanpa Instalasi)

Metode ini sangat disarankan bagi pemula karena tidak memerlukan ruang penyimpanan di komputer dan proses penyetelan yang rumit. Anda hanya memerlukan _web browser_ dan koneksi internet yang cukup stabil. Ada 2 sarana _LaTeX Editor online_ yang kami sarankan.

### _[Overleaf](https://overleaf.com)_

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/283ade7f-bee3-4abc-9226-24d2ba07eaa7" />
</P>

Overleaf merupakan layanan yang paling populer di dunia. Overleaf memiliki fitur kolaborasi _real-time_ untuk merevisi maupun menyaksikan perubahan dokumennya secara bersamaan.

> [!NOTE]
> Perlu diperhatikan bahwa akun gratisan memiliki batasan waktu kompilasi (_compile timeout_). Dokumen yang terlalu besar atau kompleks berpotensi gagal diproses akibat pembatasan ini.

### _[TeX Page](https://texpage.com)_

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/5e7acf43-5638-4598-b491-735fd0c5d36e" />
</p>

TeX Page merupakan layanan alternatif yang memiliki keseimbangan antara kemudahan penggunaan dan fitur teknis yang lengkap. Layanan ini menyediakan batas waktu kompilasi gratis hingga 30 detik, sehingga aman untuk memproses dokumen akademik berukuran besar.



## Metode _Offline_ (Instalasi Mandiri)

Metode ini cocok bagi Anda yang ingin mengerjakan dokumen secara _offline_ atau memiliki pegangan yang kuat atas privasi dokumen. Dalam metode instalasi mandiri, Anda perlu memasang dua komponen, yaitu Distribusi LaTeX (sebagai "mesin" pengolah) dan _Text/Code Editor_ (tempat Anda mengetik kode).

### _Distribusi LaTeX_

Distribusi LaTeX adalah paket lengkap yang berisi sistem _typesetting_ TeX, bahasa _markup_ LaTeX, dan komponen penunjangnya. Anda dapat memilih salah satu dari distribusi terkenal berikut sesuai dengan sistem operasi Anda:

#### [MikTeX](https://miktex.org/download)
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

Setelah instalasi MikTeX selesai, silakan aktifkan fitur instalasi otomatis dengan cara berikut:

1. Buka aplikasi **MikTeX Console** (tersedia di _start menu_).
2. Pada halaman _sidebar Overview_, pilih **_Switch to administrator mode_**.
3. Pilih _Settings_ di _sidebar_ kiri, lalu klik _tab General_.
4. Pada bagian _"you can choose whether missing packages are to be installed on-the-fly"_, ubah pilihannya menjadi **_Always install missing packages on-the-fly_**.

Setelah setelan ini aktif, MikTeX akan langsung men-_download_ paket yang diperlukan secara otomatis saat _template_ digunakan.

#### [TexLive](https://https://www.tug.org/texlive/)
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

#### [MacTeX](https://www.tug.org/mactex/mactex-download.html)
![Mac Recommended](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&label=Direkomendasikan%20untuk&color=333333)

Distribusi MacTeX sama saja seperti TeXLive. Instalasinya sangat mudah. Silakan klik tulisan MacTeX di atas, lalu _download_ sesuai sistem operasi yang Anda gunakan, kemudian jalankan _installer_ dan mulai lakukan proses instalasi seperti biasa.

### _Text/Code Editor_

_Text/code editor_ berfungsi sebagai alat bantu Anda untuk mengetik dokumen LaTeX. Alat ini sudah dilengkapi fitur _auto-completion_ dan pengatur kompilasi. Berikut adalah 3 editor yang bisa Anda gunakan:

#### [TeX Studio](https://www.texstudio.org/#download)
![Windows](https://img.shields.io/badge/Windows-k?style=flat-square&logo=windows&color=blue)
![Linux](https://img.shields.io/badge/Linux-k?style=flat-square&logo=linux&logoColor=black&color=ffff00)
![Mac](https://img.shields.io/badge/MacOS-k?style=flat-square&logo=apple&color=333333)

TeXstudio dikenal sebagai editor LaTeX yang kaya fitur dan paling ramah bagi pemula karena menyediakan pintasan kompilasi yang mudah dipakai.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/2f4b2151-defd-4cd9-8fb2-0269990344fe" />
</p>

<p align="center"><a href="https://www.texstudio.org/#download" target="_blank"><img alt="Download TeX Studio" src="https://img.shields.io/badge/Download%20TeX%20Studio-s?style=for-the-badge&color=%23330088" /></a>
</p>

> [!TIP]
> Anda juga dapat menginstalnya melalui terminal dengan menjalankan perintah berikut.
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

Editor legendaris yang menjadi basis pengembangan awal TeXstudio. Memiliki tampilan yang sederhana dan ringan.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/15dcfa32-358f-421e-8be4-8ce678eb028c" />
</p>

<p align="center"><a href="https://www.xm1math.net/texmaker/download.html" target="_blank"><img alt="Download TeX Maker" src="https://img.shields.io/badge/Download%20TeX%20Maker-s?style=for-the-badge&color=%23333333" /></a>
</p>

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

<p align="center"><a href="https://code.visualstudio.com/download" target="_blank"><img alt="Download VS Code" src="https://img.shields.io/badge/Download%20Visual%20Studio%20Code-s?style=for-the-badge&color=blue" /></a>
</p>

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





<h1 align="center">
<picture>
<source srcset="https://github.com/user-attachments/assets/5163e579-165d-4279-9138-587780e08b34" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/c64ff792-0b25-40e0-bd22-fb418434a8ca" />
</picture>
Memperoleh <i>Template</i>
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>


## Macam-macam _Template_

Pada pembaruan **Versi 2**, template telah disederhanakan menjadi 4 rumpun utama yang dapat dipilih sesuai kebutuhan tugas Anda:

- **Artikel**. _Template_ untuk menyusun artikel biasa maupun artikel ilmiah.
- **Makalah**. _Template_ untuk menyusun makalah, sebagai makalah biasa atau makalah untuk penugasan.
- **Lembar Jawaban**. _Template_ yang berisi soal jawab dalam bentuk lembar jawaban (seperti artikel).
- **Buku Tugas**. _Template_ yang berisi soal jawab dalam bentuk seperti buku (ada halaman sampul dan seperti makalah).

## Struktur Direktori Proyek

Berbeda dengan berkas konvensional yang disimpan dalam satu file tunggal, proyek LaTeX terdiri atas kumpulan aset yang terorganisasi. Pastikan Anda mengekstrak berkas template ke dalam sebuah _folder_ khusus seperti struktur di bawah ini:

```
🗁 Nama Tugas Anda
├── 🗁 image            <-- Tempat menyimpan aset gambar/diagram
├── 🗁 pdf              <-- Tempat hasil cetak dokumen eksternal
├── 🗁 preset           <-- Pengaturan mesin utama template
├── 🗁 section          <-- File teks bab/bagian tempat Anda mengetik tulisan
├── artikelmakalah.cls  <-- Document class untuk template
├── glossary.tex        <-- Tempat mengisi daftar istilah (glosarium)
├── main.tex            <-- File utama yang akan dijalankan (bisa diganti namanya)
├── variable.tex        <-- Tempat mengisi identitas diri dan kampus
└── reference.bib       <-- Tempat menaruh daftar pustaka/sitasi
```

## Men-_download Template_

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
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/c64ff792-0b25-40e0-bd22-fb418434a8ca" />
</picture>
Menyiapkan <i>Template</i> ke <i>LaTeX Editor</i>
<picture>
<source srcset="https://github.com/user-attachments/assets/2e77e475-90ff-45a9-88fd-93459bd456b6" media="(prefers-color-scheme: dark)" />
<img align="center" height="64pt" src="https://github.com/user-attachments/assets/eda1c879-88f4-45e0-946a-7a2945e102ff" />
</picture>
</h1>

Setelah Anda memperoleh _template_ ini dan telah ditempatkan di direktori yang mudah dijangkau, sekarang Anda siapkan _template_-nya ke _LaTeX editor_ agar bisa digunakan untuk menulis dokumen seperti yang Anda inginkan. Proses penyiapan ini dibagi menjadi dua jenis, yaitu untuk [metode _compile_ lewat layanan _online_](#%EF%B8%8F-metode-online-tanpa-instalasi) dan [metode _compile offline_/mandiri](#%EF%B8%8F-metode-offline-instalasi-mandiri) dengan seperangkat keperluan yang telah Anda instal.

## Metode _Online_

### Overleaf

Untuk memakai Overleaf, Anda perlu memiliki akun/mendaftarkan akunnya terlebih dulu. Silakan kunjungi https://overleaf.com lalu _signin/login_ dengan menggunakan _e-mail_, akun Google, ORCID, atau bahkan dengan akun _e-campus_.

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

Sampai di sini, persiapan Anda telah selesai. Mari pelajari dasar penulisan teks pada halaman panduan selanjutnya.

<p align="center">
<a href="https://github.com/yoelwep13578/Latex-Template-UnivTerbuka/wiki/Pengenalan-LaTeX">
<img alt="Static Badge" src="https://img.shields.io/badge/Pengenalan%20LaTeX-package?style=for-the-badge&label=Selanjutnya&color=white">
</a>
</p>