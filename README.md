Nama ; baruna akbar rizqi
Kelas;trpl1b
Nim;362458302069

Dokumentasi Implementasi RBAC (Role-Based Access Control)
1. Pendahuluan
Role-Based Access Control (RBAC) merupakan mekanisme pengamanan yang digunakan untuk mengatur hak akses pengguna berdasarkan peran (role) yang dimilikinya. Implementasi RBAC memastikan bahwa setiap pengguna hanya dapat melakukan tindakan sesuai dengan kewenangannya, sehingga keamanan sistem lebih terjamin dan risiko penyalahgunaan dapat diminimalisir.
Dalam proyek ini, RBAC diterapkan pada sistem pengelolaan data menggunakan autentikasi JWT (JSON Web Token). Setiap pengguna harus melakukan proses login terlebih dahulu untuk memperoleh token akses, yang kemudian digunakan untuk mengakses endpoint tertentu berdasarkan hak akses perannya.


2. Mekanisme Autentikasi (Authentication)
Sistem menggunakan endpoint:
POST /auth/login
Pengguna memasukkan username dan password. Jika kredensial valid, server memberikan respon berupa JWT. Token ini berisi informasi pengguna seperti:
id
username
waktu token dibuat (iat)
waktu token kadaluarsa (exp)

Ini adaah untuk regis dari adminya dan ini berfungsi dapat dilihat di bawah apabila berhasil maka akan user regis apabila tidak maka akan muncul 404 di nomer 201 itu yang mana bisa terjadi karena codenya di visual code yang mana bisa saja tidak ada fungtionnya atau memang salah 
Mekanisme Otorisasi (Authorization)
Setiap request ke endpoint yang dilindungi harus menyertakan token melalui header:

Authorization: Bearer <token>
Jika token valid dan role pengguna sesuai, maka tindakan diizinkan. Sebaliknya, jika tidak memiliki hak akses, server menolak permintaan.
 ini adalah contoh yang salag karena belum memasukkan barear tokenya yang didapatkan dari adminn tadi 
ini apabila file tersebut tidak ada atau sudah terhapus

Dan ini merupakan contoh yang nemar dan itu berhasil

4. Penggunaan RBAC pada Endpoint
Berikut adalah endpoint yang mengimplementasikan RBAC dalam file Postman:
a. Login Admin
Method: POST
URL: /auth/login
Fungsi:
Mengautentikasi admin untuk menerima JWT sebagai akses lebih lanjut.

Berikut adalah contoh token jwt untuk auth nya 

Kesimpulan
Implementasi RBAC pada sistem ini berhasil membatasi hak akses berdasarkan role pengguna. Dengan penerapan JWT sebagai mekanisme autentikasi, setiap endpoint penting dapat dipastikan hanya diakses oleh pengguna yang berwenang. Hal ini membantu sistem menjadi lebih aman, terstruktur, dan profesional dalam pengelolaan data.
