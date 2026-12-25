# Modul 7: Inheritance dan Overriding dengan Python

Kumpulan contoh dan latihan praktikum Python tentang **pewarisan kelas (inheritance)**, **penggantian metode (overriding)**, dan penggunaan `super()`. Contoh-contoh ini ditujukan untuk pemula yang sedang mempelajari pemrograman berorientasi objek (OOP).

## Tujuan pembelajaran

Setelah mempelajari isi folder ini, kamu diharapkan dapat:

- memahami hubungan antara kelas, objek, atribut, dan metode;
- menggunakan inheritance untuk memakai kembali kode dari kelas induk;
- membuat metode kelas anak dengan perilaku khusus melalui overriding;
- memanggil kembali metode atau konstruktor kelas induk dengan `super()`;
- memahami polimorfisme dan membedakannya dari overloading.

## Konsep utama

### Kelas dan objek

**Kelas** adalah cetak biru untuk membuat objek. **Objek** adalah hasil yang dibuat dari kelas tersebut. Atribut menyimpan data objek, sedangkan metode adalah fungsi yang dimiliki kelas.

Metode objek biasanya menerima parameter `self`. `self` merujuk pada objek yang sedang menjalankan metode. Metode khusus `__init__` dijalankan saat objek dibuat dan sering digunakan untuk mengisi atribut awal.

### Inheritance (pewarisan)

Inheritance memungkinkan sebuah kelas memakai atribut dan metode dari kelas lain. Kelas yang mewariskan disebut **kelas induk** (*parent/superclass*), sedangkan kelas yang menerima warisan disebut **kelas anak** (*child/subclass*).

```python
class Animal:
    def speak(self):
        print("Hewan bersuara")

class Dog(Animal):
    pass

dog = Dog()
dog.speak()
```

`Dog(Animal)` berarti `Dog` mewarisi dari `Animal`. `pass` menandakan bahwa kelas `Dog` belum menambahkan isi sendiri; objek `Dog` tetap dapat menggunakan `speak()` yang diwarisinya.

### Overriding (mengganti metode)

Overriding terjadi ketika kelas anak menyediakan metode dengan nama yang sama seperti metode kelas induknya. Pemanggilan metode pada objek anak akan menggunakan versi yang sesuai dengan kelas anak tersebut.

```python
class Dog(Animal):
    def speak(self):
        print("Guk guk")
```

Overriding berguna ketika beberapa jenis objek memiliki tindakan bernama sama tetapi cara kerjanya berbeda.

### `super()`

`super()` digunakan untuk memanggil implementasi metode kelas induk. Contohnya, `super().__init__(...)` menjalankan konstruktor induk agar atribut umum tetap dibuat, lalu kelas anak dapat menambahkan atributnya sendiri.

```python
class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id
```

Jika kelas anak memiliki `__init__` sendiri tetapi tidak memanggil konstruktor induk, atribut yang biasanya dibuat oleh konstruktor induk tidak otomatis tersedia.

### Polimorfisme

Polimorfisme memungkinkan kode memanggil metode yang sama pada objek berbeda, sementara setiap objek dapat memberikan perilaku yang berbeda. Contohnya, fungsi perhitungan bunga dapat memanggil `get_interest_rate()` tanpa perlu mengetahui apakah objeknya rekening tabungan atau deposito.

### Overloading dan Python

Overloading biasanya berarti memiliki beberapa metode bernama sama dengan parameter berbeda. Python tidak menyimpan beberapa definisi metode dengan nama sama di satu kelas: definisi yang muncul belakangan akan menggantikan definisi sebelumnya.

Untuk menerima variasi jumlah argumen, salah satu cara sederhana adalah menggunakan nilai parameter default, misalnya `def add(self, a, b, c=0)`.

## Isi folder

| Berkas | Materi |
|---|---|
| `KonsepInheritance.py` | Kelas anak mewarisi metode kelas induk tanpa menambahkan metode sendiri. |
| `SingleInheritance.py` | Pewarisan tunggal: `Bird` mewarisi `move()` dari `Animal` dan menambahkan `fly()`. |
| `SubclassdariSuperclass.py` | Contoh lain kelas anak menggunakan metode induk dan menambahkan metodenya sendiri. |
| `PewarisanBertingkat.py` | Pewarisan bertingkat: `Penguin` mewarisi kemampuan melalui `Bird` dari `Animal`. |
| `KonsepOverriding.py` | Kelas anak mengganti metode `sound()` milik kelas induk. |
| `LatihanOverriding.py` | `Student` dan `Teacher` memiliki implementasi `greet()` yang berbeda. |
| `OverridingMetode.py` | `Car` meng-override metode kendaraan dan juga memanggil implementasi induk dengan `super()`. |
| `MetodeSuper().py` | Menginisialisasi data induk dan menampilkan data tambahan milik `Employee`. |
| `LatihanInheritance.py` | `Student` dan `Teacher` mewarisi data `Person`, lalu menambahkan data masing-masing. |
| `TokoOnlineInheritance.py` | `Electronic` dan `Clothing` mewarisi informasi umum dari `Product`. |
| `TugasInheritance.py` | `Book` dan `Laptop` mewarisi informasi produk dan menambahkan atribut khusus. |
| `StudiKasusOverriding.py` | Jenis rekening meng-override metode untuk menentukan suku bunga. |
| `TugasBankAccountOverriding.py` | Menggabungkan overriding dan polimorfisme untuk menghitung bunga berbagai rekening. |
| `OverloadingTidakDidukungPython.py` | Memperlihatkan efek definisi metode bernama sama dan penggunaan parameter default. |

## Menjalankan contoh

Pastikan Python 3 sudah terpasang. Tidak ada pustaka tambahan yang perlu diinstal. Buka terminal di folder ini, lalu jalankan berkas yang ingin dipelajari:

```powershell
python .\SingleInheritance.py
python .\LatihanInheritance.py
python .\TugasBankAccountOverriding.py
```

Nama berkas `MetodeSuper().py` mengandung tanda kurung, jadi gunakan tanda kutip:

```powershell
python ".\MetodeSuper().py"
```

Setiap berkas merupakan contoh mandiri. Coba jalankan satu per satu, perhatikan hasilnya, lalu ubah nilai atau isi metode untuk melihat pengaruhnya.

## Urutan belajar yang disarankan

1. Mulai dari `SingleInheritance.py` dan `KonsepInheritance.py`.
2. Pelajari overriding melalui `KonsepOverriding.py` dan `LatihanOverriding.py`.
3. Pelajari `super()` melalui `MetodeSuper().py` dan `LatihanInheritance.py`.
4. Amati penerapannya pada produk dan rekening bank.
5. Akhiri dengan `OverloadingTidakDidukungPython.py`.

## Ringkasan

- **Inheritance** membantu kelas anak memakai ulang kode kelas induk.
- **Overriding** memungkinkan kelas anak menyesuaikan metode yang diwarisinya.
- **`super()`** memungkinkan kelas anak menjalankan metode kelas induk, lalu melanjutkan perilaku khususnya.
- **Polimorfisme** membuat kode umum dapat bekerja dengan berbagai objek yang memiliki metode bernama sama.
