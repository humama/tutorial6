## Reflection 1
<details>
<summary> Commit 1 Reflection notes</summary>

Pertama, fungsi `handle_connection()` menerima parameter `stream` yang merupakan sebuah instance dari `TcpStream`. Parameter `stream` ini kemudian dibungkus (di-*wrap*) menggunakan `BufReader` untuk meningkatkan efisiensi dalam proses pembacaan data dari stream tersebut. Setelah itu, method `lines()` akan menghasilkan sebuah iterator `Lines` yang berisi setiap baris hasil pembacaan dari `buf_reader`.

Selanjutnya, method `map()` digunakan untuk mentransformasikan setiap elemen pada iterator tersebut dengan cara memanggil method `unwrap()` pada masing-masing hasil pembacaan. Hasil transformasi ini akan membentuk sebuah iterator baru bertipe `Map`.

Kemudian, method `take_while()` dipanggil pada iterator `Map` tersebut untuk melakukan penyaringan, yaitu dengan terus mengambil baris selama belum ditemukan baris kosong. Terakhir, method `collect()` digunakan untuk mengubah iterator tersebut menjadi sebuah koleksi, yang kemudian disimpan dalam variabel `http_request`.

Macro `println!()` selanjutnya digunakan untuk mencetak isi dari koleksi `http_request` ke dalam console.

</details>

## Reflection 2
<details>
<summary> Commit 2 Reflection notes</summary>

Fungsi `fs::read_to_string()` digunakan untuk membaca isi dari file `hello.html`, kemudian method `unwrap()` dipanggil untuk memperoleh nilai hasil pembacaannya. Selanjutnya, konten dari file `hello.html` yang telah diperoleh tersebut disimpan ke dalam variabel `contents`.

Variabel `response` merupakan sebuah string yang merepresentasikan HTTP response, yang terdiri dari status line, header `Content-Length`, serta response body. String ini disusun sedemikian rupa sehingga nilai untuk status line, header `Content-Length`, dan response body diambil masing-masing dari variabel `status_line`, `length`, dan `contents`.

Karena method `stream.write_all()` hanya menerima data dalam bentuk bytes sebagai argumen, maka variabel `response` perlu dikonversi terlebih dahulu menjadi bytes menggunakan method `response.as_bytes()`. Terakhir, HTTP response tersebut dituliskan ke dalam TCP stream agar dapat dikirim kembali ke pihak yang mengirimkan request.

![Commit 2 screen capture](assets/images/commit2.png)
</details>

## Reflection 3
<details>
<summary> Commit 3 Reflection notes</summary>


```rust
 let (status_line, filename) = if request_line == "GET / HTTP/1.1" {
     ("HTTP/1.1 200 OK", "hello.html")
 } else {
     ("HTTP/1.1 404 NOT FOUND", "404.html")
 };
```

Kode di atas merupakan potongan kode yang diambil dari method `handle_connection()` pada file `src/main.rs`. Pada potongan tersebut, dilakukan pengecekan terhadap HTTP request yang diterima dengan menggunakan ekspresi *if-else*. Ekspresi ini akan mengembalikan nilai `("HTTP/1.1 200 OK", "hello.html")` apabila HTTP request mengarah ke path `'/'`, dan nilai `("HTTP/1.1 404 NOT FOUND", "404.html")` apabila request mengarah ke path selain `'/'`.

Nilai tuple yang dihasilkan kemudian di-*assign* ke variabel `status_line` dan `filename` secara berurutan. Variabel `status_line` digunakan untuk menentukan status dari HTTP response yang akan dikirimkan, sedangkan variabel `filename` dimanfaatkan oleh fungsi `fs::read_to_string()` untuk menentukan file mana yang akan dibaca dan dijadikan sebagai response body.

Sebelumnya, saya menuliskan kode untuk melakukan pengecekan HTTP request sebagai berikut:

```rust
if request_line == "GET / HTTP/1.1" {
    let status_line = "HTTP/1.1 200 OK";
    let contents = fs::read_to_string("hello.html").unwrap();
    let length = contents.len();

    let response = format!(
        "{status_line}\r\nContent-Length: {length}\r\n\r\n{contents}"
    );

    stream.write_all(response.as_bytes()).unwrap();
} else {
    let status_line = "HTTP/1.1 404 NOT FOUND";
    let contents = fs::read_to_string("404.html").unwrap();
    let length = contents.len();

    let response = format!(
        "{status_line}\r\nContent-Length: {length}\r\n\r\n{contents}"
    );

    stream.write_all(response.as_bytes()).unwrap();
}
```

Pada potongan kode tersebut, terlihat adanya duplikasi di beberapa bagian. Sebagai contoh, variabel `status_line`, `contents`, `length`, dan `response` didefinisikan dua kali pada dua cabang kondisi yang berbeda. Perbedaan di antara keduanya hanya terletak pada nilai yang diberikan kepada variabel-variabel tersebut. Selain itu, variabel `response` serta pemanggilan method `stream.write_all()` memiliki struktur yang sama pada kedua cabang kondisi.

Kondisi ini termasuk *code smell* karena adanya pengulangan kode yang tidak perlu. Oleh karena itu, perlu dilakukan proses *refactoring* agar duplikasi dapat dihilangkan. Dengan melakukan *refactoring*, kode menjadi lebih ringkas, mudah dibaca, dan lebih terstruktur.

Berikut image yang menunjukkan response dari GET request ke <a>http://127.0.0.1:7878/bad</a>:
 
![Commit 3 screen capture](assets/images/commit3.png)
</details>

## Reflection 4
<details>
<summary> Commit 4 Reflection notes</summary>

Ketika sebuah request masuk, program akan menerima dan memproses request tersebut menggunakan salah satu thread yang tersedia. Apabila semua thread sedang sibuk, maka program tidak dapat menangani request baru karena tidak ada thread yang siap untuk memprosesnya.

Jika dilihat pada file `src/main.rs`, program yang dibuat hanya memanfaatkan satu thread, yaitu *main thread*. Karena hanya terdapat satu thread yang bertugas memproses request, program tidak bisa menangani request lain selama proses tersebut masih berjalan.

Akibatnya, ketika sebuah request dikirim ke endpoint `'/sleep'` tepat sebelum request lain dikirim ke endpoint `'/'`, maka request kedua akan mengalami penundaan. Request tersebut harus menunggu hingga request pertama selesai diproses dan menerima response terlebih dahulu.

</details>

## Reflection 5
<details>
<summary> Commit 5 Reflection notes</summary>

Sebuah *thread pool* merupakan kumpulan thread yang digunakan untuk menjalankan task-task yang diberikan secara *concurrent*. Ketika sebuah task diterima oleh *thread pool*, task tersebut akan dimasukkan ke dalam sebuah *queue* yang berisi daftar task yang menunggu untuk dieksekusi. Selanjutnya, thread yang sedang tidak aktif akan memeriksa *queue* tersebut. Jika terdapat task yang tersedia, maka thread akan mengambil task dari *queue* dan langsung mengeksekusinya. Karena setiap thread dapat berjalan secara bersamaan, masing-masing thread dalam *thread pool* mampu mengerjakan task yang berbeda pada waktu yang sama tanpa perlu menunggu thread lain selesai.

Penerapan *design pattern thread pool* memiliki beberapa keunggulan dibandingkan penggunaan thread secara manual. Salah satu perbedaan utama adalah lebih sedikitnya proses alokasi dan dealokasi thread beserta resource yang digunakan. Hal ini dikarenakan *thread pool* hanya membuat sejumlah thread pada saat inisialisasi awal. Selain itu, thread yang telah menyelesaikan task tidak langsung dihapus, melainkan tetap aktif dan menunggu task berikutnya di dalam *queue* internal. Dengan pendekatan ini, overhead akibat pembuatan dan penghancuran thread dapat dikurangi secara signifikan.

</details>

## Bonus Reflection
<details>
<summary> Commit Bonus Reflection notes</summary>

Perbedaan utama antara function `new` dan `build` terletak pada *return type* serta mekanisme penanganan error yang digunakan. Function `build` tidak memakai macro `assert!` untuk melakukan validasi terhadap argumen `size`, melainkan memanfaatkan varian `Err` dari enum `Result`.

Apabila function `build` menerima input yang tidak valid, maka function tersebut akan mengembalikan nilai `Err` yang berisi instance `PoolCreationError` sebagai representasi terjadinya kesalahan dalam proses pembuatan *thread pool*. Sebaliknya, jika input yang diterima valid, function `build` akan mengembalikan nilai `Ok` yang berisi instance `ThreadPool` yang baru.

Dengan kata lain, function `build` memiliki *return type* berupa `Result<ThreadPool, PoolCreationError>`, berbeda dengan function `new` yang hanya memiliki *return type* `ThreadPool`. Penggunaan `Result` sebagai *return type* memungkinkan error yang terjadi di dalam function `build` untuk dipropagasikan ke bagian pemanggil, sehingga dapat ditangani (*di-handle*) dengan lebih fleksibel.

</details>