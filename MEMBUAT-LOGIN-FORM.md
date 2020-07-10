     ### Sebelum membuat login form kita harus mendownload Bootstrap dan CodeIgniter terlebih dahulu
***

![image](https://user-images.githubusercontent.com/62319394/87133411-796ec280-c2c1-11ea-806d-f45656808c05.png)
![image](https://user-images.githubusercontent.com/62319394/87133830-14679c80-c2c2-11ea-9ee1-659b19cdeb0f.png)


      ### Selanjutnya download template bootstrap, disini saya menggunakan stisila..
![image](https://user-images.githubusercontent.com/62319394/87149805-1d189c80-c2db-11ea-84c9-ea2c554d60bd.png)

      ### file yang di download tadi kita ekstrak lalu kita pindahkan dari folder download ke folder xampp >> htdocs
![image](https://user-images.githubusercontent.com/62319394/87150156-c069b180-c2db-11ea-86a5-d7bb83a524cd.png)

      ### Selanjutnya create database dengan nama system_login, lalu  buat table id, first name, last name, email, password, date create, dan date update
![image](https://user-images.githubusercontent.com/62319394/87150432-3c63f980-c2dc-11ea-8c13-60364b4ad464.png)

       ### Selanjutnya buat konfigurasi di bagian app.php yang berada di folder app/config
![image](https://user-images.githubusercontent.com/62319394/87151008-4c300d80-c2dd-11ea-98b0-3c9fa66bcaef.png)

      ### Selanjutnya di bagian konfigurasi database, 
      ### ubah bagian
      ### 'hostname' => 'localhost',
      ### 'database' => 'sistem_login',
![tekweb1](https://user-images.githubusercontent.com/62319394/87151349-e1cb9d00-c2dd-11ea-80cc-4876de65a8b3.png)

      ### Lalu di file env di rename, beri titik di depannya jadi .env
![image](https://user-images.githubusercontent.com/62319394/87151850-c1501280-c2de-11ea-9a36-3645d81756d8.png)

     ### Dibagian CI_ENVIRONMENT ubah menjadi (CI_ENVIRONMENT = development)
![tekweb2](https://user-images.githubusercontent.com/62319394/87152009-17bd5100-c2df-11ea-93f4-c2aecb81b8e6.png)

     ### Lalu buka folder template yang kita download tadi, kemudian pindahkan folder seperti di atas, pindahkan ke dalam htdoc/file project tadi/folder
![image](https://user-images.githubusercontent.com/62319394/87152207-7aaee800-c2df-11ea-91c1-5893da4567b5.png)

     ### Selanjutnya di dalam folder view buatlah folder lagi dengan namanya template, 
     ### Lalu di dalam folder template kita buat lagi file content.php, footer.php, header.php, lalu wrapper.php.
     ###  di folder view kita buat lagi file login.php sama register.php

![image](https://user-images.githubusercontent.com/62319394/87152899-bdbd8b00-c2e0-11ea-82bf-8e4f03495d09.png)

     ### lalu buka lah folder public>>page kemudian cari auth login lalu copy semua codenya
![image](https://user-images.githubusercontent.com/62319394/87153289-708de900-c2e1-11ea-84e2-e716b66781dc.png)


     ### Kemudian pastekan codingan tersebut kedalam login.php, nah karena tadi kita buat file header sama footer, 
     ### maka kodingan login tadi di pecah menjadi tiga bagian, yaitu bagian header di cut pindah ke header.php sama footer di cut pindah ke footer.php
![image](https://user-images.githubusercontent.com/62319394/87153722-1e00fc80-c2e2-11ea-8eea-44cd6333d127.png)

     ### Selanjutnya kita masuk ke folder controlser lalu buat new file dengan nama user.php
![image](https://user-images.githubusercontent.com/62319394/87158962-ba2f0180-c2ea-11ea-991f-36de2da8179c.png)

     ### kemudian bukalah folder view, pilih content.php lalu kita buat tampilan untuk pemanggilan di controller user,
     ###  kodingannya seperti gambar di bawah. Untuk variablenya bebas disini kita pakai $tampil
![image](https://user-images.githubusercontent.com/62319394/87159221-345f8600-c2eb-11ea-9208-abca57c3ea71.png)

       ### kemudianbuka file wrapper.php terus buat lah pemangilan seperti gambar dibawah ini
![image](https://user-images.githubusercontent.com/62319394/87159702-f3b43c80-c2eb-11ea-80ed-ac298e2c7a31.png)

       ### Konfigurasikan di bagian routes.php kemudian di bagian index ubah ke user
![image](https://user-images.githubusercontent.com/62319394/87160152-b69c7a00-c2ec-11ea-8286-ee1738b37fd3.png)

      ### Kemudian itu kita coba untuk run
![image](https://user-images.githubusercontent.com/62319394/87160296-f4999e00-c2ec-11ea-8855-caac9d18320c.png)

      ### lalu untuk register tinggal copy template autoh register, kemudian hapus bagian footer sama header, karena sudah ada
![image](https://user-images.githubusercontent.com/62319394/87161127-40007c00-c2ee-11ea-93c0-6b8227a2fb89.png)

        ### untuk di bagian controller >> user tambahi fungsi pemanggilan register
![image](https://user-images.githubusercontent.com/62319394/87161235-6e7e5700-c2ee-11ea-94e5-b138594c9452.png)

      ### Kemudian run, maka hasilnya akan seperti gambar diatas
![image](https://user-images.githubusercontent.com/62319394/87161351-9a014180-c2ee-11ea-9626-84e7d1a866f6.png)

     ### Kemudian buatlah kodingan seperti di bawah untuk fungsi penginputan ke database
![image](https://user-images.githubusercontent.com/62319394/87161495-cfa62a80-c2ee-11ea-817b-f065a14b7c49.png)

      ### lalu kita buat file M_user.php di Model, kemudiaan kita isikan kodingan seperti di bawah
![image](https://user-images.githubusercontent.com/62319394/87161619-fc5a4200-c2ee-11ea-9b47-b3a8e3ba40bd.png)

     ### di atas beri kodingan validasi seperti di ini untuk login
![image](https://user-images.githubusercontent.com/62319394/87161852-480ceb80-c2ef-11ea-88e1-4af11e5a5320.png)

     ### untuk step yang terahir buat kodingan koneksi.php untuk mengoneksikan ke databasenya, lalu simpan di luat folder
![image](https://user-images.githubusercontent.com/62319394/87161895-58bd6180-c2ef-11ea-8aba-3d4fa7fe6ed7.png)

                                                                   ## LALU COBALAH LOGIN
![image](https://user-images.githubusercontent.com/62319394/87162081-a639ce80-c2ef-11ea-8005-c05dc660c083.png)












 













