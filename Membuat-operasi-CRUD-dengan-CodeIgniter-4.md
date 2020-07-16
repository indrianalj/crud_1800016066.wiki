Langkah-langkah :
1.	Buat file baru bernama M_update.php dalam folder Models berfungsi untuk get_user agar mengambil data dalam database dengan menginisialisasi id_us, saveUser untuk menyimpan data yang sudah di edit atau ditambahkan, lalu deleteUser untuk menghapus data dan updateUser untuk melakukan tambah data. Lakukan seperti skrip pada gambar berikut
![1](https://user-images.githubusercontent.com/62321656/87677020-7da84d80-c7a3-11ea-8b8d-0a091e2f2a28.png)

2.	Buat file baru bernama User.php dalam folder Models. Index berfungsi untuk menampilkan halaman user_dasbor dan melihat apakah sudah login atau belum. fungsi tambahdata untuk menampilkan halaman menambahkan data, fungsi save untuk menyimpan data di database, fungsi delete untuk menghapus user id dalam database, fungsi edit untuk mengubah data yang sudah ada dengan memanggil id data dalam database dan fungsi updateData untuk menambahakan data. Seperti pada gambar dibawah ini
![2a](https://user-images.githubusercontent.com/62321656/87676230-89dfdb00-c7a2-11ea-8253-02974996478c.png)
![2b](https://user-images.githubusercontent.com/62321656/87676241-8d736200-c7a2-11ea-84b1-41e27547d315.png)


3.	Buat file baru bernama user_dasbor.php dalam folder Views. Menambahkan alert untuk melakukan peringatan apakah ingin menghapus data pada bagian skrip fungsi hapus. dengan kode seperti dibawah ini
![3a](https://user-images.githubusercontent.com/62321656/87676268-95cb9d00-c7a2-11ea-960e-f3c0be84fce6.png)
![3b](https://user-images.githubusercontent.com/62321656/87676301-a0863200-c7a2-11ea-9dc1-a658b0965770.png)

4.	Buat file baru dalam folder Views dengan nama tambah.php, berfungsi agar dapat masuk ke halaman tambah data. lakukan dengan kode seperti dibawah ini
![4](https://user-images.githubusercontent.com/62321656/87676318-a8de6d00-c7a2-11ea-9fc4-4bc7e5708395.png)

5.	Buat file baru dalam folder Views dengan nama editdata.php. file ini berfungsi untuk masuk ke halaman edit. Lakukan dengan kode seperti dibawah ini 
![5](https://user-images.githubusercontent.com/62321656/87676333-ad0a8a80-c7a2-11ea-98bf-e542d4e05062.png)


6.	Redirect dari login ke user
Terakhir kita akan redirect ke halaman user apabila berhasil login. Pada artikel sebelumnya yang sudah kita buat yaitu tentang login form, kita hanya tinggal mengganti viewnya saja ketika login berhasil.
![direct](https://user-images.githubusercontent.com/62321656/87677305-ceb84180-c7a3-11ea-94c8-b77edb7a11a7.png)

7.	Maka akan menghasilkan output seperti di bawah ini
-	Tampilan login form, ketika kita Log in maka akan otomatis masuk ke dalam daftar user
![6a](https://user-images.githubusercontent.com/62321656/87676358-b7c51f80-c7a2-11ea-95fa-cbdb55aafc5b.png)


-	Tampilan daftar user
![6b](https://user-images.githubusercontent.com/62321656/87677350-dbd53080-c7a3-11ea-8408-d02bbd740663.png)

-	Tampilan edit data
![6c](https://user-images.githubusercontent.com/62321656/87677398-e7c0f280-c7a3-11ea-8fe5-0e56fdc04933.png)

-	tampilan hapus data akan menghasilkan alert
![6d](https://user-images.githubusercontent.com/62321656/87677874-746bb080-c7a4-11ea-885e-8d49e91a9284.png)

-	tampilan tambah data
![6e](https://user-images.githubusercontent.com/62321656/87677847-6d44a280-c7a4-11ea-985a-afe0f356a063.png)

Sekian artikel dari saya. lebih dan kurangnya saya mohon agar dimaklumi.