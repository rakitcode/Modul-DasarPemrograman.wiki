# Prerequisite: Prepare Environment 🛠️

Sebelum kita memulai petualangan coding dengan bahasa C, kita perlu menyiapkan environtment yang bisa menunjang kita dalam melakukan eksplorasi Bahasa C. Di halaman ini, kita akan membahas cara menginstal semua yang dibutuhkan. Baik pengguna **Windows, macOS, maupun Linux**.

> **Sekilas Tentang IDE**: Mungkin Anda pernah mendengar istilah IDE (Integrated Development Environment). Secara sederhana, IDE adalah aplikasi perangkat lunak yang menyediakan berbagai alat yang dibutuhkan oleh programmer untuk menulis, menguji, dan menjalankan kode program dalam satu tempat yang terintegrasi. **Visual Studio Code** (VS Code) adalah editor source code buatan Microsoft yang beroperasi pada komputer desktop dan kompatibel dengan sistem operasi Windows, macOS, dan Linux. VS Code cocok untuk beragam bahasa pemrograman. Selain itu, editor ini memiliki ekosistem extension yang luas yang dapat mendukung berbagai bahasa pemrograman lainnya. Karena serbaguna dan memiliki extension yang beragam, Visual Studio Code menjadi pilihan populer di kalangan developer untuk beragam tugas pemrograman.

---

## Langkah 1: Instalasi Visual Studio Code

Teks editor adalah tempat kita akan menulis kode. VS Code sangat populer karena ringan, gratis, dan punya banyak ekstensi yang membantu. Langkah ini berlaku untuk semua sistem operasi.

1.  **Unduh VS Code**: Buka situs resminya di [https://code.visualstudio.com/](https://code.visualstudio.com/) dan unduh installer yang sesuai untuk sistem operasi Kita (Windows, macOS, atau Linux).
2.  **Jalankan Installer**: Buka file yang sudah diunduh dan ikuti petunjuk instalasi.
    *   **Untuk Pengguna Windows**: Saat instalasi, **pastikan Kita mencentang semua opsi di bagian "Other"**, terutama `Add to PATH`. Ini sangat penting!
3.  **Instal Ekstensi C/C++**: Buka VS Code, pergi ke menu **Extensions** (ikon balok di samping). Cari dan instal ekstensi **"C/C++"** dari Microsoft. Ini akan memberikan fitur seperti *syntax highlighting* dan *IntelliSense*.

---

## Langkah 2: Instalasi C/C++ Compiler

Compiler adalah program yang akan menerjemahkan kode C yang kita tulis menjadi program yang bisa dijalankan oleh komputer.

### Untuk Pengguna Windows
Di Windows, kita akan menginstal **MinGW-w64**, yang menyediakan GCC (GNU Compiler Collection).

Pilih **salah satu** dari dua opsi di bawah ini untuk menginstal MinGW.

### Opsi 1:
1. **Unduh MinGW**: Lakukan instalasi compiler MinGW, download melalui [sourceforge.net/projects/mingw/](https://sourceforge.net/projects/mingw/).
2. Sama seperti VSCode, jalankan program installer tersebut. Setelah itu, installer akan mulai menginstall. 
3. Klik Install dan Continue.
4. Setelah MinGW terinstalasi, pilih Mark for Installation di checkbox mingw32-base dan mingw32-gcc-g++.
5. Setelah itu, pilih Installation lalu Apply Changes.
6. **Tambahkan MinGW ke PATH Windows**: Ini adalah langkah krusial agar compiler bisa diakses dari mana saja.
    * Buka File Explorer, dan navigasi ke folder instalasi MinGW. Secara default, path-nya adalah `C:\MinGW\bin`. **Copy** path ini.
    * Tekan tombol Windows, ketik `env`, dan pilih **"Edit the system environment variables"**.
    * Di jendela yang muncul, klik **"Environment Variables..."**.
    * Di bagian "System variables", cari dan klik dua kali variabel `Path`.
    * Klik **"New"**, lalu **paste** path yang tadi Anda copy (`C:\MinGW\bin`).
    * Klik "OK" di semua jendela untuk menyimpan perubahan.
7. Sekarang, kalian bisa jalankan `gcc nama_file.c -o nama_program` untuk mengompilasi program C kalian.

### Opsi 2:

1.  **Unduh MSYS2**: Cara termudah menginstal MinGW adalah melalui MSYS2. Buka [https://www.msys2.org/](https://www.msys2.org/) dan unduh installer-nya.
2.  **Instal MSYS2**: Jalankan installer dan ikuti petunjuknya. Biarkan lokasi instalasi default di `C:\msys64`.
3.  **Buka Terminal MSYS2**: Setelah instalasi selesai, jalankan "MSYS2 MSYS" dari Start Menu.
4.  **Update Paket**: Ketik perintah berikut di terminal MSYS2, lalu tekan Enter. Tunggu hingga proses selesai.
    ```bash
    pacman -Syu
    ```
    Jika terminal meminta untuk ditutup, tutup saja, lalu buka lagi dan jalankan perintah yang sama sekali lagi untuk memastikan semua sudah ter-update.
5.  **Instal MinGW Compiler**: Sekarang, instal toolchain compiler GCC (yang berisi compiler untuk C) dengan perintah berikut:
    ```bash
    pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
    ```
    Tekan Enter untuk memilih semua paket default.
6.  **Tambahkan MinGW ke PATH Windows**: Ini adalah langkah krusial agar compiler bisa diakses dari mana saja.
    * Buka File Explorer, pergi ke `C:\msys64\ucrt64\bin`. **Copy** path ini.
    * Tekan tombol Windows, ketik `env`, dan pilih **"Edit the system environment variables"**.
    * Di jendela yang muncul, klik **"Environment Variables..."**.
    * Di bagian "System variables", cari dan klik dua kali variabel `Path`.
    * Klik **"New"**, lalu **paste** path yang tadi Anda copy (`C:\msys64\ucrt64\bin`).
    * Klik "OK" di semua jendela untuk menyimpan perubahan.

---

### Untuk Pengguna macOS

macOS sudah dilengkapi dengan toolchain bernama **Xcode Command Line Tools**, yang di dalamnya terdapat compiler **Clang** (sepenuhnya kompatibel dengan GCC untuk keperluan kita).

1.  **Buka Terminal**: Kita bisa menemukannya di `Applications/Utilities/Terminal.app` atau cari lewat Spotlight.
2.  **Jalankan Perintah Instalasi**: Ketik perintah berikut di terminal dan tekan Enter.
    ```bash
    xcode-select --install
    ```
3.  Sebuah window akan muncul meminta Kita untuk menginstal tools. Klik **"Install"** dan setujui lisensinya. Proses ini akan mengunduh dan menginstal semua yang dibutuhkan.

---

### Untuk Pengguna Linux

Di Linux, kita akan menginstal paket `build-essential` (Debian/Ubuntu) atau "Development Tools" (Fedora/CentOS) yang berisi GCC dan perangkat development lainnya.

1.  **Buka Terminal**.
2.  **Jalankan perintah sesuai distribusi Linux Kita**:
    *   **Untuk Debian/Ubuntu/Mint**:
        ```bash
        sudo apt update && sudo apt install build-essential
        ```
    *   **Untuk Fedora/CentOS/RHEL**:
        ```bash
        sudo dnf groupinstall "Development Tools"
        ```
    *   **Untuk Arch Linux**:
        ```bash
        sudo pacman -S base-devel
        ```

---

## Langkah 3: Verifikasi Instalasi

Untuk memastikan semuanya siap, mari kita periksa versi compiler.

1.  **Tutup semua terminal** yang sedang terbuka (jika ada). Buka terminal baru (Command Prompt/PowerShell di Windows, atau Terminal di macOS/Linux).
2.  Ketik perintah berikut untuk mengecek versi compiler:
    ```bash
    gcc --version
    ```
    Jika Kita pengguna macOS, Kita juga bisa menggunakan `clang --version`. Jika instalasi berhasil, akan muncul informasi versi compiler.

---

## Langkah 4: Instalasi Ekstensi Code Runner (Opsional tapi Direkomendasikan)

Setelah compiler berhasil terinstal, ada satu ekstensi lagi yang akan sangat mempermudah hidup kita: **Code Runner**. Ekstensi ini memungkinkan kita untuk menjalankan file C dengan satu klik atau shortcut keyboard, tanpa perlu mengetik perintah `gcc` secara manual di terminal setiap saat.

1.  Buka kembali **Visual Studio Code**.
2.  Pergi ke menu **Extensions** (ikon balok di samping, atau `Ctrl+Shift+X`).
3.  Di kotak pencarian, ketik `Code Runner`.
4.  Pilih ekstensi **Code Runner** dari developer **.jun Han** dan klik **Install**.

### Konfigurasi Code Runner
Agar lebih optimal, ada dua pengaturan yang sangat disarankan untuk diaktifkan:

1.  **Buka Settings**: Klik ikon gerigi (⚙️) di pojok kiri bawah VS Code, lalu pilih **Settings** (atau gunakan shortcut `Ctrl+,`).
2.  **Cari Pengaturan Code Runner**: Di kotak pencarian Settings, ketik `Code Runner`.
3.  **Aktifkan "Run in Terminal"**: Cari pengaturan `Code-runner: Run In Terminal` dan **centang kotaknya**. Ini akan membuat program berjalan di terminal VS Code, sehingga Anda bisa memberikan input jika program memintanya (misalnya menggunakan `scanf`).
4.  **Aktifkan "Save File Before Run"**: Cari pengaturan `Code-runner: Save File Before Run` dan **centang kotaknya**. Ini memastikan file Anda selalu tersimpan sebelum dijalankan, jadi Anda tidak akan menjalankan versi kode yang lama.

Dengan ekstensi ini, Anda bisa menjalankan kode C dengan cara:
- Klik kanan di dalam file kode Anda dan pilih **Run Code**.
- Atau gunakan shortcut `Ctrl+Alt+N`.

---

## 🎥 Video Tutorial Instalasi
Jika Anda lebih suka mengikuti panduan visual, kami telah menyiapkan link youtube video tutorial untuk setiap sistem operasi:

|   Sistem Operasi   |                                 Link Video Tutorial                                  |
| :----------------: | :----------------------------------------------------------------------------------: |
|    **Windows**     | [Instalasi VSCode dan MinGW di Windows](https://www.youtube.com/watch?v=9563Y0kxxzM) |
|     **macOS**      |      [Setup VSCode C/C++ di macOS](https://www.youtube.com/watch?v=fnMw8Taz7cY)      |
| **Linux (Ubuntu)** | [Setup VSCode C/C++ di Linux (Ubuntu)](https://www.youtube.com/watch?v=4e7pa6Pf3VQ)  |

---
<p align="center">
  <b>© 2025 Tim RakitCode Academy.</b>
</p>