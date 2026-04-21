## Reflection 1
<details>
<summary> Commit 1 Reflection notes</summary>

Pertama, fungsi `handle_connection()` menerima parameter `stream` yang merupakan sebuah instance dari `TcpStream`. Parameter `stream` ini kemudian dibungkus (di-*wrap*) menggunakan `BufReader` untuk meningkatkan efisiensi dalam proses pembacaan data dari stream tersebut. Setelah itu, method `lines()` akan menghasilkan sebuah iterator `Lines` yang berisi setiap baris hasil pembacaan dari `buf_reader`.

Selanjutnya, method `map()` digunakan untuk mentransformasikan setiap elemen pada iterator tersebut dengan cara memanggil method `unwrap()` pada masing-masing hasil pembacaan. Hasil transformasi ini akan membentuk sebuah iterator baru bertipe `Map`.

Kemudian, method `take_while()` dipanggil pada iterator `Map` tersebut untuk melakukan penyaringan, yaitu dengan terus mengambil baris selama belum ditemukan baris kosong. Terakhir, method `collect()` digunakan untuk mengubah iterator tersebut menjadi sebuah koleksi, yang kemudian disimpan dalam variabel `http_request`.

Macro `println!()` selanjutnya digunakan untuk mencetak isi dari koleksi `http_request` ke dalam console.

</details>