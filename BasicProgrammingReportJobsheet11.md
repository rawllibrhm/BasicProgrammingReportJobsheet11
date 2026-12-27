<div align="right">**DASAR PEMROGRAMAN 2026**</div>

---

<div align="center">

**JOBSHEET 12**

# FUNCTIONS 1

**Praktikum Dasar Pemrograman – Java**

</div>

| Keterangan | Detail |
|---|---|
| Mata Kuliah | Dasar Pemrograman |
| Pertemuan | 12 |
| Durasi | Praktikum dan tugas mandiri |
| Materi Pendukung | Materi Functions 1 |
| Prasyarat | Memahami dasar Java, class, `main()`, tipe data, dan pemanggilan program |
| Nama | Raul Ibrahim Hernov |
| NIM | 264107020258 |
| Program Studi | D-IV Teknik Informatika |
| Kelas | TI_1I |
| Nomor Absen | 25 |

---

## A. Learning Outcomes

Setelah menyelesaikan jobsheet ini, saya diharapkan bisa:

- Membuat fungsi (*function*) di Java tanpa parameter.
- Membuat fungsi yang menggunakan parameter.
- Membuat fungsi yang mengembalikan nilai dengan `return`.
- Menggunakan parameter `varargs` untuk menerima banyak data.
- Memahami perbedaan program yang menggunakan fungsi dan yang tidak menggunakan fungsi.
- Menggunakan fungsi untuk menyelesaikan masalah sederhana.

> **Info:** Fungsi adalah bagian program yang dibuat untuk menjalankan tugas tertentu. Fungsi bisa dipanggil kembali saat dibutuhkan, sehingga kode tidak perlu ditulis berulang kali.

## B. Experiment Map

| Percobaan | Studi Kasus | Materi | Konsep Baru |
|---|---|---|---|
| 1 | Menu kafe | Fungsi tanpa parameter | `static`, `void`, pemanggilan fungsi |
| 2 | Data pelanggan kafe | Fungsi dengan parameter | Parameter dan argument |
| 3 | Perhitungan harga | Fungsi dengan nilai balik | `return` dan tipe data fungsi |
| 4 | Daftar pengunjung | Fungsi varargs | Parameter dengan jumlah data bebas |
| 5 | Perhitungan bangun | Fungsi dan tanpa fungsi | Penggunaan ulang fungsi |

## C. Step-by-Step Instructions

Setiap percobaan dikerjakan secara berurutan. Buat file Java sesuai nama yang diminta, tulis kode, jalankan program, lalu amati hasilnya.

---

# Experiment 1: Creating a Function Without Parameters

Pada percobaan pertama, saya membuat fungsi bernama `Menu()` untuk menampilkan daftar menu kafe. Fungsi ini tidak menerima data dari luar dan tidak mengembalikan nilai.

### Step 1: Membuat file Java

Buat file bernama `Cafe25.java`, kemudian tulis kerangka program berikut.

```java
public class Cafe25 {
    public static void main(String[] args) {

    }
}
```

### Step 2: Membuat fungsi Menu

Tambahkan fungsi `Menu()` di dalam class. Fungsi menggunakan `static void` karena tidak mengembalikan nilai.

```java
public static void Menu() {
    System.out.println("===== CAFE RESTAURANT MENU =====");
    System.out.println("1. Black Coffee - Rp 15,000");
    System.out.println("2. Cappuccino - Rp 20,000");
    System.out.println("3. Latte - Rp 22,000");
    System.out.println("4. Teh Tarik - Rp 12,000");
    System.out.println("5. Toast - Rp 10,000");
    System.out.println("6. Fried Noodles - Rp 18,000");
    System.out.println("================================");
}
```

### Step 3: Memanggil fungsi dari main

```java
public static void main(String[] args) {
    Menu();
}
```

### Step 4: Jalankan program

**Contoh hasil:**

```text
===== CAFE RESTAURANT MENU =====
1. Black Coffee - Rp 15,000
2. Cappuccino - Rp 20,000
3. Latte - Rp 22,000
4. Teh Tarik - Rp 12,000
5. Toast - Rp 10,000
6. Fried Noodles - Rp 18,000
================================
```


### Questions for Experiment 1

1. **Apakah fungsi tanpa parameter harus menggunakan `void`?**

   Tidak harus. Fungsi tanpa parameter juga bisa mengembalikan nilai. Contohnya:

   ```java
   public static int menuCount() {
       return 6;
   }
   ```

   Fungsi tersebut tidak menerima parameter, tetapi mengembalikan angka 6.

2. **Apa perbedaan menampilkan menu tiga kali dengan fungsi dan tanpa fungsi?**

   Dengan fungsi, saya cukup memanggil `Menu();` sebanyak tiga kali. Tanpa fungsi, semua perintah untuk menampilkan menu harus ditulis ulang. Jadi, fungsi membuat kode lebih singkat dan mudah diperbaiki.

3. **Apa yang terjadi jika `static` dihapus dari fungsi `Menu()`?**

   Program akan error jika fungsi dipanggil langsung dari `main()`. Hal ini karena `main()` adalah fungsi static, sedangkan fungsi non-static harus dipanggil melalui objek.

4. **Apakah fungsi `Menu()` boleh ditulis setelah `main()`?**

   Boleh. Posisi penulisan fungsi di dalam class tidak mengubah hasil program. Program tetap mulai berjalan dari `main()`.

5. **Apa manfaat menggunakan fungsi?**

   Kode bisa digunakan kembali, lebih rapi, tidak banyak pengulangan, dan lebih mudah diperbaiki.

---

# Experiment 2: Creating a Function With Parameters

Pada percobaan kedua, fungsi `Menu()` diberi parameter berupa nama pelanggan dan status member. Dengan parameter, fungsi bisa menerima data yang berbeda setiap kali dipanggil.

### Step 1: Membuat fungsi dengan parameter

```java
public static void Menu(String customerName, boolean isMember) {
    System.out.println("Welcome, " + customerName + "!");

    if (isMember) {
        System.out.println(
            "You are a member, enjoy 10% off every purchase!"
        );
    }
}
```

### Step 2: Memanggil fungsi

```java
public static void main(String[] args) {
    Menu("Andi", true);
    Menu("Budi", false);
}
```

### Step 3: Jalankan program

**Contoh hasil:**

```text
Welcome, Andi!
You are a member, enjoy 10% off every purchase!
Welcome, Budi!
```

### Questions for Experiment 2

1. **Apa kegunaan parameter pada fungsi?**

   Parameter digunakan untuk menerima data dari luar fungsi. Pada contoh ini, `customerName` untuk nama pelanggan dan `isMember` untuk status member.

2. **Apa perbedaan parameter dan argument?**

   Parameter adalah variabel yang ditulis saat membuat fungsi, sedangkan argument adalah nilai yang dikirim saat fungsi dipanggil. Contohnya, `String customerName` adalah parameter dan `"Andi"` adalah argument.

3. **Apa yang terjadi jika jumlah atau tipe argument tidak sesuai?**

   Program akan mengalami error saat proses kompilasi karena data yang dikirim tidak sesuai dengan parameter fungsi.

4. **Bagaimana cara menambahkan diskon Happy Hour?**

   Saya menambahkan parameter `visitHour`. Jika pelanggan datang antara pukul 14.00 sampai 16.00, program menampilkan diskon Happy Hour sebesar 20%.

   Contoh kondisi:

   ```java
   if (visitHour >= 14 && visitHour <= 16) {
       System.out.println("Happy Hour discount 20%!");
   }
   ```

5. **Apa hasil perubahan variabel di dalam fungsi?**

   Jika nilai parameter diubah di dalam fungsi, variabel asli di `main()` tidak ikut berubah. Java mengirim salinan nilai ke parameter fungsi.

> **Catatan:** Parameter membuat fungsi lebih fleksibel karena satu fungsi bisa digunakan untuk beberapa pelanggan dengan data yang berbeda.

---

# Experiment 3: Creating a Function With a Return Value

Pada percobaan ketiga, saya membuat fungsi untuk menghitung total harga pesanan. Fungsi ini mengembalikan hasil perhitungan menggunakan `return`.

### Step 1: Membuat fungsi perhitungan

```java
public static int calculateTotalPrice25(
        int menuChoice, int itemCount) {

    int[] itemPrices = {
        15000, 20000, 22000, 12000, 10000, 18000
    };

    int totalPrice =
        itemPrices[menuChoice - 1] * itemCount;

    return totalPrice;
}
```

### Step 2: Memanggil fungsi

```java
public static void main(String[] args) {
    int total = calculateTotalPrice25(3, 2);
    System.out.println("Total price: Rp" + total);
}
```

### Step 3: Jalankan program

**Contoh hasil:**

```text
Total price: Rp44000
```

Perhitungan tersebut berasal dari harga Latte Rp22.000 dikali 2 porsi, sehingga totalnya Rp44.000.

### Questions for Experiment 3

1. **Apa tipe nilai balik fungsi tersebut?**

   Tipe nilai baliknya adalah `int`, karena hasil perhitungan berupa bilangan bulat. Fungsi menggunakan `return` untuk mengirim hasil ke bagian program yang memanggilnya.

2. **Apa yang terjadi jika hasil fungsi tidak disimpan?**

   Program tetap bisa menjalankan fungsi, tetapi hasil perhitungannya tidak digunakan. Jika `return` dihapus dari fungsi bertipe `int`, program akan error karena fungsi wajib mengembalikan nilai.

3. **Bagaimana jika nomor menu tidak tersedia?**

   Jika nomor menu di luar 1 sampai 6, program bisa mengalami error karena posisi array tidak tersedia. Untuk mengatasinya, perlu ditambahkan pengecekan nomor menu sebelum menghitung harga.

4. **Bagaimana cara membuat fungsi diskon?**

   Saya membuat fungsi `calculateDiscount()` untuk menghitung diskon berdasarkan kode promo. Kode `DISCOUNT50` memberi diskon 50%, sedangkan `DISCOUNT30` memberi diskon 30%. Member mendapat tambahan diskon 10%. Jika kode salah, program menampilkan pesan bahwa kode promo tidak valid.

> **Info:** `return` digunakan untuk mengirimkan hasil dari fungsi. Tipe data yang dikembalikan harus sesuai dengan tipe data yang ditulis pada deklarasi fungsi.

---

# Experiment 4: Varargs Functions

Pada percobaan keempat, saya mempelajari `varargs`. Varargs membuat fungsi bisa menerima argument dengan jumlah yang berbeda-beda.

### Step 1: Membuat fungsi varargs

```java
static void listVisitors(String... visitorNames) {
    System.out.println("Visitor Name List:");

    for (String name : visitorNames) {
        System.out.println("- " + name);
    }
}
```

### Step 2: Memanggil fungsi dengan jumlah data berbeda

```java
public static void main(String[] args) {
    listVisitors("Ali", "Budi", "Citra");
    listVisitors("Andi");
    listVisitors("Doni", "Eti", "Fahmi", "Galih");
}
```

### Step 3: Jalankan program

**Contoh hasil:**

```text
Visitor Name List:
- Ali
- Budi
- Citra

Visitor Name List:
- Andi

Visitor Name List:
- Doni
- Eti
- Fahmi
- Galih
```

### Questions for Experiment 4

1. **Apa arti `String... visitorNames`?**

   Artinya fungsi bisa menerima banyak nama dengan jumlah yang tidak harus sama. Bahkan fungsi bisa dipanggil tanpa argument.

2. **Bagaimana cara menggunakan varargs di dalam fungsi?**

   Varargs bisa digunakan seperti array. Data dapat dibaca menggunakan perulangan `for` atau `foreach`.

3. **Apa aturan penggunaan varargs di Java?**

   - Varargs harus menjadi parameter terakhir.
   - Dalam satu fungsi hanya boleh ada satu parameter varargs.

4. **Bagaimana cara menghitung beberapa harga sekaligus?**

   Saya bisa membuat fungsi `calculateTotalPurchase(int... prices)` untuk menjumlahkan semua harga yang dikirim. Fungsi tersebut dapat menerima satu, tiga, atau lima harga sekaligus.

> **Catatan:** Varargs memudahkan kita ketika jumlah data yang dikirim ke fungsi belum tentu sama.

---

# Experiment 5: Writing Programs With Functions and Without Functions

Pada percobaan kelima, saya membandingkan program yang menggunakan fungsi dan program yang tidak menggunakan fungsi. Contoh perhitungan yang digunakan adalah luas persegi panjang dan volume balok.

### Step 1: Menentukan rumus

- Luas persegi panjang = panjang × lebar.
- Volume balok = panjang × lebar × tinggi.

### Step 2: Membuat fungsi

```java
static int calculateArea(int length, int width) {
    return length * width;
}

static int calculateVolume(
        int height, int length, int width) {
    return calculateArea(length, width) * height;
}
```

### Step 3: Menjalankan program

Contoh nilai yang digunakan:

- Panjang = 4
- Lebar = 3
- Tinggi = 5

**Hasil perhitungan:**

| Perhitungan | Rumus | Hasil |
|---|---|---:|
| Luas | 4 × 3 | 12 |
| Volume | 4 × 3 × 5 | 60 |

**Pembahasan:**

Hasil program yang menggunakan fungsi dan tanpa fungsi tetap sama. Menurut saya, program dengan fungsi lebih mudah dibaca karena rumus cukup dibuat satu kali dan bisa dipanggil kembali.

### Questions for Experiment 5

1. **Apa keuntungan menggunakan fungsi?**

   Kode lebih rapi, tidak banyak pengulangan, dan lebih mudah digunakan kembali.

2. **Apakah hasil program berubah jika menggunakan fungsi?**

   Tidak. Jika rumus dan nilai input sama, hasil perhitungannya juga sama.

3. **Mengapa fungsi memudahkan perbaikan program?**

   Karena jika ada rumus yang perlu diperbaiki, kita cukup mengubah bagian fungsi tersebut tanpa harus mencari banyak kode yang sama.

---

## D. Independent Assignment

Pada bagian ini saya mengerjakan tiga tugas yang menggunakan fungsi untuk menyelesaikan masalah.

# Assignment 1: Solid Geometry Program

Saya membuat program `CylinderCone25.java` untuk menghitung beberapa bangun ruang, yaitu luas lingkaran, volume tabung, luas permukaan tabung, dan volume kerucut.

### Fungsi yang digunakan

- Menghitung luas lingkaran.
- Menghitung volume tabung.
- Menghitung luas permukaan tabung.
- Menghitung volume kerucut.
- Menampilkan pilihan menu dan menerima input pengguna.

### Rumus

| Perhitungan | Rumus |
|---|---|
| Luas lingkaran | π × r² |
| Volume tabung | π × r² × t |
| Luas permukaan tabung | 2 × π × r × (r + t) |
| Volume kerucut | ⅓ × π × r² × t |

### Contoh hasil pengujian

| Perhitungan | Input | Hasil |
|---|---|---:|
| Luas lingkaran | r = 7 | 153,94 |
| Volume tabung | r = 7, t = 10 | 1.539,38 |
| Luas permukaan tabung | r = 7, t = 10 | 747,70 |
| Volume kerucut | r = 3, t = 4 | 37,70 |

Program juga memeriksa input. Jika jari-jari atau tinggi kurang dari atau sama dengan 0, pengguna diminta memasukkan nilai yang benar. Jika pilihan menu salah, program menampilkan pesan pilihan tidak valid.

---

# Assignment 2: Waste Bank

Saya membuat program `WasteBank25.java` untuk mencatat berat sampah dari beberapa pelanggan bank sampah. Harga sampah yang digunakan adalah Rp3.000 per kilogram.

### Fungsi yang digunakan

- `inputDeposits()` untuk memasukkan berat sampah.
- `displayDeposits()` untuk menampilkan data setoran.
- `totalDeposits()` untuk menghitung total berat sampah.
- `calculateBalance()` untuk menghitung uang yang diterima.
- `topDepositor()` untuk mencari pelanggan dengan setoran paling banyak.

### Contoh hasil pengujian

| Pelanggan | Berat Sampah |
|---|---:|
| 1 | 12,5 kg |
| 2 | 8 kg |
| 3 | 20,25 kg |
| 4 | 15 kg |
| **Total** | **55,75 kg** |

Pelanggan nomor 3 memiliki setoran paling banyak, yaitu 20,25 kg.

Perhitungan uang yang diterima:

`20,25 × Rp3.000 = Rp60.750`

Jika jumlah pelanggan kurang dari 1, program menampilkan pesan bahwa jumlah pelanggan minimal adalah 1.

---

# Assignment 3: Laundry Summary

Saya membuat program `LaundrySummary25.java` untuk mencatat berat laundry selama enam hari dengan empat jenis layanan.

### Jenis layanan

1. Wash & Dry.
2. Wash & Iron.
3. Iron Only.
4. Express.

Program menggunakan array dua dimensi untuk menyimpan berat laundry setiap hari. Fungsi digunakan untuk memasukkan data, menampilkan tabel, menghitung total, mencari layanan paling banyak, mencari hari paling ramai, dan menghitung pendapatan.

### Hasil pengujian

| Layanan | Total Berat |
|---|---:|
| Wash & Dry | 100 kg |
| Wash & Iron | 140 kg |
| Iron Only | 48 kg |
| Express | 34 kg |

- Layanan paling banyak adalah **Wash & Iron**, yaitu 140 kg.
- Hari paling ramai adalah **Sabtu**, dengan total 82 kg.
- Total pendapatan dari semua layanan adalah **Rp2.368.000**.

Pada bagian (b), program dikembangkan agar jumlah layanan dan jumlah hari bisa dimasukkan oleh pengguna. Jadi, ukuran array tidak harus selalu sama.

---

## E. Conclusion

Dari praktikum Jobsheet 12 ini, saya memahami bahwa fungsi digunakan untuk membagi program menjadi beberapa bagian yang lebih sederhana.

Saya belajar membuat fungsi tanpa parameter, fungsi dengan parameter, fungsi yang mengembalikan nilai menggunakan `return`, dan fungsi dengan `varargs`. Saya juga memahami bahwa fungsi bisa digunakan kembali sehingga kode tidak perlu ditulis berulang kali.

Menurut saya, penggunaan fungsi sangat membantu saat membuat program yang memiliki banyak proses, seperti program menu kafe, perhitungan bangun ruang, bank sampah, dan laundry.

---

<div align="center">

**DASAR PEMROGRAMAN 2026**  
**POLITEKNIK NEGERI MALANG**

</div>
