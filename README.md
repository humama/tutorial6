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