# Modul 2: Perulangan 🔄

## Pengenalan Perulangan

Perulangan atau *looping* memungkinkan kita untuk mengeksekusi potongan kode berulang-ulang hingga mencapai suatu kondisi. Ada 3 jenis perulangan dalam bahasa C, yaitu `for`, `while`, dan `do-while`.

Dalam merancang perulangan, kita setidaknya harus mengetahui 3 komponen:
1. Kondisi awal perulangan.
2. Kondisi pada saat perulangan.
3. Kondisi yang harus dipenuhi agar perulangan berhenti.

# Jenis-Jenis Perulangan

## 1. Perulangan `for`

Berikut format dasar struktur perulangan `for` dalam bahasa C:

```c
for (inisialisasi_statement; kondisi/ekspresi; update_statement) {

    // Potongan kode yang dieksekusi

}
```

- **Inisialisasi Statement**: Digunakan untuk inisialisasi variabel yang akan digunakan dalam perulangan. Hanya dijalankan sekali pada awal perulangan.
- **Kondisi/Ekspresi**: Dievaluasi sebelum setiap iterasi. Jika bernilai `TRUE`, kode di dalam blok akan dieksekusi. Jika `FALSE`, perulangan berhenti.
- **Update Statement**: Dieksekusi setelah kode di dalam blok selesai dijalankan, biasanya untuk increment atau decrement variabel.

### Contoh Program

```c
#include <stdio.h>

int main() {
    int i;

    for (i = 0; i < 10; i++) {
        printf("Hello World!\n");
    }
    
    return 0;
}
```

**Penjelasan**:
1. Awalnya, `i` bernilai 0.
2. Periksa apakah `i < 10`. Jika `TRUE`, jalankan kode di dalam blok `for` yakni print Hello World!.
3. Setelah menjalankan kode, lakukan `i++` (increment `i`).
4. Ulangi langkah 2 dan 3 hingga `i < 10` bernilai `FALSE`.

**Output**:
```
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
Hello World!
```
> Apakah nama variabelnya harus selalu i?
Tidak.
> 
> Kita juga bisa menggunakan nama lain.

## 2. Perulangan `while`

Berbeda dengan perulangan `for`, dimana ketiga syarat (kondisi awal perulangan, kondisi pada saat perulangan, dan kondisi akhir perulangan) ditulis dalam 1 baris perintah, seperti : `for (i = 1; i < 5; i++)`. Di dalam perulangan `While`, ketiga kondisi ini saling terpisah.

```c
// Inisialisasi
while (ekspresi/kondisi) {
    /* Potongan kode yang dieksekusi
    .
    .
    .
    Update (increment/decrement) */
}
```

### Cara Kerja
- Periksa kondisi. Jika `TRUE`, jalankan kode di dalam blok.
- Setelah menjalankan kode, periksa kondisi lagi.
- Ulangi hingga kondisi bernilai `FALSE`.

### Contoh Program

```c
#include <stdio.h>

int main() {
    int i = 0;

    while (i < 10) {
        printf("Hello World! ke-%d \n", i);
        i++;
    }
    
    return 0;
}
```

**Penjelasan**:
- `i` diinisialisasi ke 0.
- Selama `i < 10`, cetak `"Hello World! ke-i"` dan tambahkan `i` sebanyak 1.
- Perulangan berhenti saat `i >= 10`.

<div align="center">
    <img src="https://github.com/rakitcode/MiniBootcamp-DasProg/blob/main/images/2/for-while.jpg?raw=true" alt="Analogi For While">
</div>

## 3. Perulangan `do-while`

Perulangan `do-while` mirip dengan `while`, tetapi kode di dalam blok dijalankan setidaknya satu kali sebelum memeriksa kondisi.

```c
do {
    /* Potongan kode yang dieksekusi
    .
    .
    .
    Update (increment/decrement) */
} while (ekspresi/kondisi);
```

### Cara Kerja
- Jalankan kode di dalam blok `do` terlebih dahulu.
- Periksa kondisi. Jika `TRUE`, ulangi langkah 1.
- Jika `FALSE`, hentikan perulangan.

### Contoh Program

```c
#include <stdio.h>

int main() {
    int num = 0;

    do {
        printf("Num sekarang adalah %d\n", num);
        printf("Masukkan bilangan integer positif (-1 untuk keluar): ");
        scanf("%d", &num);
    } while (num != -1);

    return 0;
}
```

**Penjelasan**:
- Program akan menampilkan nilai `num` dan meminta input dari pengguna.
- Perulangan berlanjut selama `num` tidak sama dengan -1.

Jadi, Perulangan do–while akan melakukan perulangan sebanyak 1 kali terlebih dahulu, lalu mengecek kondisi yang ada di dalam kurung.

Jadi, perbedaannya:
> “Perulangan do/while akan mengecek kondisi di belakang (sesudah mengulang),  sedangkan while akan mengecek kondisi di depan atau awal (sebelum mengulang).”


## Perulangan Bersarang (Nested Loop)

Di dalam blok perulangan, kita juga dapat membuat perulangan.

Ini disebut dengan nested loop atau perulangan bersarang atau perulangan di dalam perulangan.


### Contoh Program

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

**Output**:
```
* 
* * 
* * * 
* * * * 
* * * * * 
```

**Penjelasan**:
- Perulangan luar (`i`) berjalan dari 1 hingga 5.
- Untuk setiap `i`, perulangan dalam (`j`) berjalan dari 1 hingga `i`, mencetak `*` sebanyak `i` kali.

> Pada output tersebut, kita dapat melihat bahwa jumlah bintang pada setiap baris bertambah sesuai dengan nomor barisnya. Perulangan Bersarang (Nested Loop) sangat berguna untuk menghasilkan pola seperti ini, serta untuk berbagai aplikasi lain yang memerlukan iterasi di dalam iterasi, seperti pengolahan matriks atau tabel.

# Break dan Continue

Keyword break dan continue digunakan untuk mengendalikan (kontrol) alur pada perulangan, Berikut penjelasannya.

## `break`

Perintah `break` digunakan untuk menghentikan perulangan (secara paksa). Apabila perintah `break` pada suatu perulangan dijalankan, maka perulangan tersebut akan dihentikan (secara paksa) dari titik dimana perintah break muncul.

### Contoh Program

```c
#include <stdio.h>

int main() {
    int i;

    for (i = 1; i <= 6; i++) {
        printf("%d\n", i);
        if (i == 4) {
            break;
        }
    }

    return 0;
}
```

**Output**:
```
1
2
3
4
```

**Penjelasan**:
- Perulangan berhenti saat `i == 4` karena perintah `break`.


## `continue`

Kebalikan dari perintah `break`, perintah `continue` digunakan untuk melanjutkan perulangan. Pada perulangan, apabila menemui perintah `continue`, maka perintah-perintah dibawah `continue` akan diabaikan dan kembali akan mengevaluasi `ekspresi/kondisi`. Sedangkan pada perulangan for akan langsung mengekekusi bagian `update_statement` kemudian mengevaluasi `ekspresi/kondisi`.

### Contoh Program

```c
#include <stdio.h>

int main() {
    int i;

    for (i = 1; i <= 6; i++) {
        if (i == 4) {
            continue;
        }
        printf("%d\n", i);
    }

    return 0;
}
```

**Output**:
```
1
2
3
5
6
```

**Penjelasan**:
- Saat `i == 4`, perintah `printf` dilewati, dan perulangan melanjutkan ke iterasi berikutnya.

## Infinite Loop

*Infinite loop* adalah perulangan yang tidak pernah berhenti karena kondisi penghentian tidak pernah terpenuhi.

### Contoh

```c
#include <stdio.h>

int main() {
    int i;
    for (i = 1; i <= 100; i--) {
        // Perulangan tak akan pernah berhenti
    }

    return 0;
}
```

**Penjelasan**:
- Karena `i--`, nilai `i` akan terus berkurang, dan kondisi `i <= 100` selalu `TRUE`, sehingga perulangan tidak berhenti.

**Catatan**:
- Pastikan untuk memahami perbedaan antara `while` dan `do-while`, terutama dalam hal pengecekan kondisi.
- Gunakan `break` dan `continue` dengan bijak untuk mengontrol alur perulangan.
- Hindari *infinite loop* dengan memastikan kondisi penghentian perulangan dapat tercapai.

---

> ## Referensi

- “Modul 2: Perulangan, Array, dan String”. [github.com/AlproITS/DasarPemrograman/wiki/Modul-2:-Perulangan,-Array,-dan-String](https://github.com/AlproITS/DasarPemrograman/wiki/Modul-2:-Perulangan,-Array,-dan-String)
- “Belajar Pemrograman C #08: Memahami Blok Perulangan pada C”. [www.petanikode.com/c-perulangan/](https://www.petanikode.com/c-perulangan/)
- “Decision Making in C (if , if..else, Nested if, if-else-if )”. [www.geeksforgeeks.org/decision-making-c-cpp/](https://www.geeksforgeeks.org/decision-making-c-cpp/)
- “Tutorial Belajar C Part 37: Perulangan FOR Bahasa C”. [www.duniailkom.com/tutorial-belajar-c-perulangan-for-bahasa-c/](https://www.duniailkom.com/tutorial-belajar-c-perulangan-for-bahasa-c/)
- “Tutorial Belajar C Part 38: Perulangan WHILE Bahasa C”. [www.duniailkom.com/tutorial-belajar-c-perulangan-while-bahasa-c/](https://www.duniailkom.com/tutorial-belajar-c-perulangan-while-bahasa-c/)
- “Belajar Bahasa C : #5 Perulangan(Looping)”. [www.sobatambisius.com/2021/09/belajar-bahasa-c-5-perulanganlooping.html](https://www.sobatambisius.com/2021/09/belajar-bahasa-c-5-perulanganlooping.html)


---

<p align="center">
  <b>© 2025 Tim RakitCode Academy.</b>
</p>