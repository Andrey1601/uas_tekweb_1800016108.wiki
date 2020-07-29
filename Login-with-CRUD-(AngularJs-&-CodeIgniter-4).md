Pada kesempatan kali ini saya akan membuat sebuah web aplikasi menggunakan AngularJs (front-end) dan CodeIgniter (back-end) dengan tema Daftar Komik yang didalamnya terdapat halaman login sebagai tampilan awal dan halaman home sebagai tampilan utama, jadi ketika user melakukan pengisian username & password pada halaman login jika sesuai maka akan masuk kedalam halaman home, tetapi jika salah user akan tetap berada dihalaman login.

1.buat projek angular terlebih dahulu pada local disk C dengan peritnah
 
`ng new project-uas`

dan hasilnya kurang lebih seperti ini
![1](https://user-images.githubusercontent.com/62320463/88758808-8f222a00-d193-11ea-857f-50aaebcc16ee.png)


2. install material design pada projek angular kita dengan perintah

`ng add @angular/material`

![2](https://user-images.githubusercontent.com/62320463/88758860-b4af3380-d193-11ea-8921-56694777e55c.png)


3. buat component baru hapus, home, login, tambah dengan perintah

`ng g c login // untuk halaman login`

`ng g c home // untuk halaman home`

`ng g c tambah // untuk dialog tambah data`

`ng g c hapus // untuk dialog hapus`

dan hasil foldernya akan seperti ini

![3](https://user-images.githubusercontent.com/62320463/88758942-de685a80-d193-11ea-9adc-89975427d1ab.png)

4. buat file `material.ts` pada folder app lalu masukan code berikut 

![4](https://user-images.githubusercontent.com/62320463/88759055-21c2c900-d194-11ea-897f-a34e657e251d.png)

![5](https://user-images.githubusercontent.com/62320463/88759042-1c657e80-d194-11ea-858d-ca65333c356b.png)

5. setelah itu pada `app.module.ts` masukan code seperti berikut

![6](https://user-images.githubusercontent.com/62320463/88759134-4a4ac300-d194-11ea-9573-e0bb4eac4742.png)

6. atur routingnya seperti berikut

![7](https://user-images.githubusercontent.com/62320463/88759177-664e6480-d194-11ea-8a29-dc4e894cc2f5.png)


7. pada `app.component.html` ubah jadi seperti ini

![8](https://user-images.githubusercontent.com/62320463/88759325-b5949500-d194-11ea-97a0-98640fb12c0a.png)

8. codingan untuk `login.component.html`

![9](https://user-images.githubusercontent.com/62320463/88759310-b0cfe100-d194-11ea-90c4-ce3028e2b1e9.png)

9. tambahkan fungsi masuk pada `login.component.ts` seperti gambar berikut, ketika usernamenya Andrey dan passwordnya 1 maka akn direct ke halaman home tetapi jika username dan password salah maka akan tetap berada pada halaman login

![10](https://user-images.githubusercontent.com/62320463/88759298-ab729680-d194-11ea-8584-37925f8fabcf.png)

10. codingan untuk `login.component.css`

![11](https://user-images.githubusercontent.com/62320463/88759294-a877a600-d194-11ea-8cb8-3d98c27aea4e.png)

11. tampilan halaman login 

![12](https://user-images.githubusercontent.com/62320463/88759289-a7467900-d194-11ea-8b8d-a5a31d0fe95e.png)

12. codingan untuk `home.component.html`

![13](https://user-images.githubusercontent.com/62320463/88759277-a1e92e80-d194-11ea-84da-7dc77b80b7f7.png)

13. codingan untuk `home.component.css` 

![14](https://user-images.githubusercontent.com/62320463/88759326-b75e5880-d194-11ea-8ae8-51b976a2b1d2.png)

14. codingn untuk `home.component.ts`

![15](https://user-images.githubusercontent.com/62320463/88759652-77e43c00-d195-11ea-812f-acdfaac9a80f.png)

![16](https://user-images.githubusercontent.com/62320463/88759636-6d29a700-d195-11ea-8c22-4bf92833259a.png)

15. dan beginilah tampilan home

![17 tampilan](https://user-images.githubusercontent.com/62320463/88759619-6733c600-d195-11ea-9089-c4877b636739.png)

16. berikutnya kita ubah codingan `tambah.component.html` menjadi seperti berikut

![18](https://user-images.githubusercontent.com/62320463/88759609-600cb800-d195-11ea-9bcf-987167b4ec75.png)

17. `tambah.component.css`

![19](https://user-images.githubusercontent.com/62320463/88759596-57b47d00-d195-11ea-95cd-92a35904aab6.png)

18. `tambah.component.ts`

![20](https://user-images.githubusercontent.com/62320463/88759589-53885f80-d195-11ea-9a07-f15489fc05f9.png)

19. tampilan dialog tambah

![21 tampilan](https://user-images.githubusercontent.com/62320463/88759586-4f5c4200-d195-11ea-9788-cedd22d2254b.png)

20. berikutnya kita ubah `hapus.component.html` menjadi seperti ini

![22](https://user-images.githubusercontent.com/62320463/88759577-4cf9e800-d195-11ea-954e-f3d89de34f47.png)

21. `hapus.component.css`

![23](https://user-images.githubusercontent.com/62320463/88759576-4b302480-d195-11ea-892e-20b8b5ea5a94.png)

22. `hapus.component.ts`

![24](https://user-images.githubusercontent.com/62320463/88759568-466b7080-d195-11ea-910b-8225490821da.png)

23. tampilan dialog hapus komik

![25](https://user-images.githubusercontent.com/62320463/88759555-3fdcf900-d195-11ea-8366-99c7720a0131.png)

24. setelah itu kita mulai membuat `rest-api` dengan framework `codeIgniter`, pertama kita buat database `project_uas` dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini

![26 php](https://user-images.githubusercontent.com/62320463/88759733-94807400-d195-11ea-9955-e174ffe03bda.png)

25. selanjutnya `config/database.php` configurasikan menjadi seperti ini agar dapat membaca database project_uas

![27](https://user-images.githubusercontent.com/62320463/88759711-89c5df00-d195-11ea-9a01-e4a5f9209077.png)

26. kita buat controller baru bernama `komik.php` dan masukan codingan fungsi CRUD seperti berikut

![28](https://user-images.githubusercontent.com/62320463/88759689-84689480-d195-11ea-9adc-8fde28109b04.png)

27. jika sudah pada `config/config.php` ubah link base_url menjadi seperti ini

![29](https://user-images.githubusercontent.com/62320463/88759676-803c7700-d195-11ea-9e95-1e13b71b9b5a.png)

28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah

` ng g service api`

jika sudah tambah fungsi" berikut

![30](https://user-images.githubusercontent.com/62320463/88759668-7ca8f000-d195-11ea-8d25-1ac8f81c258a.png)

29. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah

`ng serve`


![31](https://user-images.githubusercontent.com/62320463/88760332-06a58880-d197-11ea-9819-5eedf710d797.png)


30. dan inilah testing web aplikasi kita


![32](https://user-images.githubusercontent.com/62320463/88760308-f7263f80-d196-11ea-9915-d4df31a990ca.png)

Fungsi CRUD

* Create


![33](https://user-images.githubusercontent.com/62320463/88760289-ed9cd780-d196-11ea-933c-9a5c254600e4.png)

* Read 

![34](https://user-images.githubusercontent.com/62320463/88760250-dcec6180-d196-11ea-9f39-4023f252ed22.png)

* Update 

![35](https://user-images.githubusercontent.com/62320463/88760355-11601d80-d197-11ea-8cec-ff425c9744d6.png)


* Delete

![36](https://user-images.githubusercontent.com/62320463/88760344-0c02d300-d197-11ea-9050-673c0da94fa2.png)