# Sesi 5 - Array & String ⛓️

Modul ini akan membahas dua konsep dasar dalam pemrograman C yaitu **Array** dan **String**. Cekidot!

---

# Array

## Apa Itu Array?

Array adalah struktur data yang digunakan untuk menyimpan sekumpulan elemen dengan tipe data yang sama secara berurutan. Bayangkan array seperti rak buku dengan kotak-kotak bernomor, di mana setiap kotak menyimpan satu nilai. Array memiliki ukuran tetap (*fixed-size*) yang ditentukan saat deklarasi.

**Keunggulan Array:**
- Mengelola banyak data dengan satu nama variabel.
- Mengakses elemen dengan cepat menggunakan indeks.

## Deklarasi Array

Untuk membuat array, kita harus menentukan tipe data dan ukurannya. Berikut sintaksnya:

```c
tipe_data nama_array[ukuran];
```

**Contoh:**
```c
int angka[5]; // Array untuk menyimpan 5 bilangan bulat
```

## Inisialisasi Array

Array bisa langsung diisi dengan nilai saat dideklarasikan:

```c
tipe_data nama_array[ukuran] = {nilai1, nilai2, nilai3, ...};
```

**Contoh:**
```c
int angka[5] = {10, 20, 30, 40, 50}; // Array dengan 5 elemen
```

Jika ukuran tidak ditentukan, kompiler akan menyesuaikan dengan jumlah nilai yang diberikan:

```c
int angka[] = {1, 2, 3}; // Ukuran otomatis menjadi 3
```

**Catatan:** Jika elemen yang diinisialisasi lebih sedikit dari ukuran array, sisa elemen akan diisi dengan nol.

```c
int angka[5] = {1, 2}; // Hasil: {1, 2, 0, 0, 0}
```

## Mengakses Elemen Array

Elemen array diakses menggunakan indeks, yang dimulai dari **0** hingga **ukuran-1**.

Seperti yang telah dijelaskan sebelumnya, `array` disimpan secara sekuensial (pada blok memori secara berurutan). Lalu bagaimana kita mengakses tiap elemennya? Pengaksesan elemen pada `array` dilakukan dengan menuliskan identifier `array`-nya lalu digabung dengan menggunakan operator subscript `[]` dengan menyertakan indeks didalamnya.

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/3/array1.png?raw=true" alt="Mengakses Array">
</div>

Indeks pada `array` menggunakan `zero-based index`, yang artinya elemen pertama pada `array` ditunjukkan oleh indeks ke 0 (bukan ke 1) dan elemen terakhir ditunjukkan oleh indeks ke N-1 (misal N adalah panjang array). Elemen-elemen pada `array` dapat diperlakukan sama seperti halnya variabel. Kita dapat melakukan assignment, operasi aritmatika, dan lain-lain.

**Contoh:**
```c
#include <stdio.h>

int main() {
    int angka[5] = {10, 20, 30, 40, 50};

    printf("Elemen pertama: %d\n", angka[0]); // Output: 10
    printf("Elemen ketiga: %d\n", angka[2]);  // Output: 30

    angka[1] = 25; // Mengubah elemen kedua menjadi 25
    printf("Elemen kedua baru: %d\n", angka[1]); // Output: 25

    return 0;
}
```

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/3/array2.png?raw=true" alt="Ilustrasi Array 2">
</div>

## Jenis-Jenis Array

### 1. Array Satu Dimensi

Array satu dimensi adalah array sederhana yang menyimpan elemen dalam satu baris.

**Contoh:**
```c
int data[5] = {4, 2, 3, 6, 7};
```

**Ilustrasi:**
```
Indeks:  0   1   2   3  4
Nilai:   4   2   3   6  7
```

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/3/array-1dimensi.png?raw=true" alt="Ilustrasi Array 1 Dimensi">
</div>

### 2. Array Multidimensi

Array multidimensi menyimpan data dalam bentuk matriks (baris dan kolom). Contoh paling umum adalah array dua dimensi.

**Deklarasi dan Inisialisasi:**
```c
int matriks[2][3] = {{1, 2, 3}, {4, 5, 6}};
```

**Ilustrasi:**
```
       Kolom 0  Kolom 1  Kolom 2
Baris 0:    1       2       3
Baris 1:    4       5       6
```

**Akses Elemen:**
```c
printf("Elemen baris 1, kolom 2: %d\n", matriks[1][2]); // Output: 6
```

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/3/array-multi.png?raw=true" alt="Ilustrasi Array Multi Dimensi">
</div>

**Array Tiga Dimensi:**
```c
int kubus[2][2][2] = {{{1, 2}, {3, 4}}, {{5, 6}, {7, 8}}};
```

**Catatan:** Array multidimensi berguna untuk data kompleks seperti tabel atau kubus.

## Mengapa Array Penting?

Bayangkan Anda ingin menyadenaikan nilai 100 siswa. Tanpa array, Anda harus membuat 100 variabel terpisah (`nilai1`, `nilai2`, dll.). Dengan array, cukup satu variabel: `int nilai[100]`. Ini membuat kode lebih efisien dan mudah dikelola.

---

# String

## Apa Itu String?

String adalah kumpulan karakter yang diakhiri oleh karakter khusus bernama **null terminator** (`'\0'`). String digunakan untuk menyimpan teks, seperti nama, kalimat, atau pesan.

**Contoh:**
String "Halo" disimpan sebagai:
```
'H', 'a', 'l', 'o', '\0'
```

## Representasi String

Dalam C, string adalah array bertipe `char`. Ada dua cara mendeklarasikan string:

1. **Dengan Inisialisasi:**
```c
char teks[] = "Hello"; // Ukuran otomatis 6 (5 huruf + '\0')
```

2. **Tanpa Inisialisasi:**
```c
char nama[50]; // Kapasitas maksimum 49 karakter + '\0'
```

**Catatan:** Karakter null (`'\0'`) wajib ada untuk menandakan akhir string.

## Input String

Ada dua cara utama untuk menerima input string dari pengguna:

### 1. Menggunakan `scanf`

`scanf` membaca string hingga bertemu spasi atau enter.

**Contoh:**
```c
#include <stdio.h>

int main() {
    char nama[50];

    printf("Masukkan nama: ");
    scanf("%s", nama);

    printf("Nama Anda: %s\n", nama);

    return 0;
}
```

**Kelemahan:** Tidak bisa membaca kalimat dengan spasi (misalnya, "Budi Santoso" hanya terbaca "Budi").

### 2. Menggunakan `fgets`

`fgets` membaca satu baris teks, termasuk spasi.

**Contoh:**
```c
#include <stdio.h>

int main() {
    char kalimat[100];

    printf("Masukkan kalimat: ");
    fgets(kalimat, 100, stdin);

    printf("Kalimat Anda: %s", kalimat);

    return 0;
}
```

**Keunggulan:** Cocok untuk kalimat panjang.

**Catatan:** `fgets` menyertakan karakter newline (`\n`) jika ada ruang. Untuk menghapusnya, Anda bisa menambahkan logika tambahan.

## Manipulasi String

Library `<string.h>` menyediakan fungsi-fungsi untuk memanipulasi string. Berikut beberapa yang sering digunakan:

### 1. `strcpy()` - Menyalin String

```c
#include <stdio.h>
#include <string.h>

int main() {
    char sumber[] = "Hello";
    char tujuan[10];

    strcpy(tujuan, sumber);

    printf("Tujuan: %s\n", tujuan); // Output: Hello

    return 0;
}
```

### 2. `strcat()` - Menggabungkan String

```c
#include <stdio.h>
#include <string.h>

int main() {
    char awal[20] = "Hello";
    char tambahan[] = " World";

    strcat(awal, tambahan);

    printf("Hasil: %s\n", awal); // Output: Hello World

    return 0;
}
```

### 3. `strlen()` - Menghitung Panjang String

```c
#include <stdio.h>
#include <string.h>

int main() {
    char teks[] = "Hello";

    printf("Panjang string: %zu\n", strlen(teks)); // Output: 5

    return 0;
}
```

**Catatan:** `strlen` tidak menghitung karakter null (`'\0'`).

### 4. `strcmp()` - Membandingkan String

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[] = "Apple";
    char str2[] = "Banana";

    int hasil = strcmp(str1, str2);

    if (hasil == 0) printf("Sama\n");
    else if (hasil < 0) printf("%s lebih kecil dari %s\n", str1, str2);
    else printf("%s lebih besar dari %s\n", str1, str2);
    
    return 0;
}
```

**Output:** "Apple lebih kecil dari Banana"

**Penjelasan:**
- `0`: String sama.
- Negatif: String pertama lebih kecil (berdasarkan urutan leksikografis).
- Positif: String pertama lebih besar.

## Fungsi-Fungsi String Lainnya

Ada banyak fungsi yang bisa kita gunakan untuk memanipulasi string sesuai dengan kebutuhan. Dalam bahasa C, library `<string.h>` menyediakan berbagai fungsi untuk mengolah string. Berikut adalah beberapa fungsi yang dibagi berdasarkan kegunaannya diambil dari [www.cplusplus.com](https://cplusplus.com/):

#### Copying
|  Fungsi   |               Deskripsi                |
| :-------: | :------------------------------------: |
| `memcpy`  |          Menyalin blok memori          |
| `memmove` |        Memindahkan blok memori         |
| `strcpy`  |            Menyalin string             |
| `strncpy` | Menyalin sejumlah karakter dari string |

#### Concatenation
|  Fungsi   |                  Deskripsi                  |
| :-------: | :-----------------------------------------: |
| `strcat`  |            Menggabungkan string             |
| `strncat` | Menggabungkan sejumlah karakter dari string |

#### Comparison
|  Fungsi   |                    Deskripsi                    |
| :-------: | :---------------------------------------------: |
| `memcmp`  |          Membandingkan dua blok memori          |
| `strcmp`  |            Membandingkan dua string             |
| `strcoll` |   Membandingkan dua string menggunakan lokal    |
| `strncmp` | Membandingkan sejumlah karakter dari dua string |
| `strxfrm` |        Mengubah string menggunakan lokal        |

#### Searching
|  Fungsi   |                                          Deskripsi                                          |
| :-------: | :-----------------------------------------------------------------------------------------: |
| `memchr`  |                            Menemukan karakter dalam blok memori                             |
| `strchr`  |                     Menemukan kemunculan pertama karakter dalam string                      |
| `strcspn` |       Mendapatkan panjang segmen awal yang tidak mengandung karakter dari string lain       |
| `strpbrk` | Menemukan karakter pertama dalam string yang cocok dengan karakter apa pun dari string lain |
| `strrchr` |                     Menemukan kemunculan terakhir karakter dalam string                     |
| `strspn`  |         Mendapatkan panjang segmen awal yang hanya berisi karakter dari string lain         |
| `strstr`  |                                     Menemukan substring                                     |
| `strtok`  |                            Memisahkan string menjadi token-token                            |

#### Other
|   Fungsi   |                 Deskripsi                 |
| :--------: | :---------------------------------------: |
|  `memset`  | Mengisi blok memori dengan nilai tertentu |
| `strerror` | Mendapatkan pointer ke string pesan error |
|  `strlen`  |        Mendapatkan panjang string         |

**Catatan:** Selalu sertakan `#include <string.h>` saat menggunakan fungsi-fungsi ini.

### Tips Belajar String
- Pastikan kapasitas array cukup untuk menampung string + null terminator.
- Gunakan `fgets` untuk input yang lebih aman dibandingkan `scanf`.

---

## Kesimpulan

Array dan String adalah fondasi penting dalam pemrograman C:
- **Array**: Memudahkan penyimpanan dan pengelolaan data dalam jumlah besar.
- **String**: Membantu memproses teks dengan efisien.

---

> ## Referensi

- “Modul 2: Perulangan, Array, dan String”. [github.com/AlproITS/DasarPemrograman/wiki/Modul-2:-Perulangan,-Array,-dan-String](https://github.com/AlproITS/DasarPemrograman/wiki/Modul-2:-Perulangan,-Array,-dan-String)
- “Belajar Pemrograman C #10: Mengenal Struktur Data Array pada C”. [www.petanikode.com/c-array/](https://www.petanikode.com/c-array/)
- “Belajar Pemrograman C #14: Mengenal Tipe Data String pada C”. [www.petanikode.com/c-string/](https://www.petanikode.com/c-string/)

---

<p align="center">
  <b>© 2025 Tim RakitCode Academy.</b>
</p>