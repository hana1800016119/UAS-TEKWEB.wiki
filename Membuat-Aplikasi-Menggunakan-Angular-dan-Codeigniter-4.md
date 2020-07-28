                                                                 بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيم

Langkah - langkah : 

**1. Membuat database terlebih dahulu**
![image](https://user-images.githubusercontent.com/62321033/88694611-f5bf2d80-d12a-11ea-9533-875bc6eef808.png)

**2. Membuat Codeigniter 4**
Menambahkan script pada `app/Config/router.php`
![image](https://user-images.githubusercontent.com/62321033/88695038-8dbd1700-d12b-11ea-8ebe-701c5daa69f5.png)

Membuat file baru di dalam `app/Models` dengan nama _MobileModel.php_
![image](https://user-images.githubusercontent.com/62321033/88695327-ee4c5400-d12b-11ea-8db7-f94a2d1ab77a.png)

Membuat file baru di dalam `app/Controllers` dengan nama _MobileRestController.php_
![image](https://user-images.githubusercontent.com/62321033/88695631-5dc24380-d12c-11ea-8fd8-e86f52f214e2.png)

Membuat file baru di dalam `app/Filters` dengan nama _CorsFilter.php_
![image](https://user-images.githubusercontent.com/62321033/88695995-dd501280-d12c-11ea-863c-fc01f48dc71a.png)

**3. Membuat Angular**
- Membuat f0lder baru terlebih dahulu dengan mengetikkan _ng new buku-tamu_
- Kemudian _ng s --open_ untuk memantau tampilan project yang akan kita buat
- Menambahkan component login di dalam `app` dengan cara : 
   *membuka cmd
   *_cd buku-tamu_
   *_ng g c login_

Menambahkan script pada `app/login/login.component.html`
![image](https://user-images.githubusercontent.com/62321033/88698889-d4f9d680-d130-11ea-84aa-d84a8c7281fc.png)

Menambahkan script pada `app/login/login.component.ts`
![image](https://user-images.githubusercontent.com/62321033/88698972-f3f86880-d130-11ea-80f1-3b454663c3cb.png)

Menambahkan script pada `app/login/login.component.css`
![image](https://user-images.githubusercontent.com/62321033/88699124-2609ca80-d131-11ea-803f-203e7689faa1.png)

-Membuat folder baru didalam folder `app` dengan nama _material_ tujuannya adalah agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang.

Menambahkan script pada `app/material/material.ts`
![image](https://user-images.githubusercontent.com/62321033/88699757-f0b1ac80-d131-11ea-8e0f-60d5da2c6e06.png)

Menambahkan script pada `app/mobile/mobile.service.ts`
![image](https://user-images.githubusercontent.com/62321033/88701391-29528580-d134-11ea-843b-2f0b1be72341.png)

Menambahkan script pada `add.component.html`
![image](https://user-images.githubusercontent.com/62321033/88701556-59018d80-d134-11ea-81fc-a7beb09ba955.png)

Menambahkan script pada `add.component.ts`
![image](https://user-images.githubusercontent.com/62321033/88701655-7fbfc400-d134-11ea-835f-53557721dce2.png)

Menambahkan script pada `edit.component.html`
![image](https://user-images.githubusercontent.com/62321033/88701794-b5fd4380-d134-11ea-9b30-a920361a5aa6.png)

Menambahkan script pada `edit.component.ts`
![image](https://user-images.githubusercontent.com/62321033/88702130-260bc980-d135-11ea-9d96-577196b910ad.png)

Menambahkan script pada `index.component.html`
![image](https://user-images.githubusercontent.com/62321033/88702296-56536800-d135-11ea-9090-74317fbe9ca4.png)

Menambahkan script pada `index.component.ts`
![image](https://user-images.githubusercontent.com/62321033/88702513-a0d4e480-d135-11ea-8190-6bb382e28486.png)

Menambahkan script pada `app.component.html`
![image](https://user-images.githubusercontent.com/62321033/88702848-1e98f000-d136-11ea-9c7d-961e2c07c92f.png)

Menambahkan script pada `app.component.ts`
![image](https://user-images.githubusercontent.com/62321033/88702915-396b6480-d136-11ea-9c8d-f70aa26edc60.png)

Menambahkan script pada `app.module.ts`
![image](https://user-images.githubusercontent.com/62321033/88703023-615ac800-d136-11ea-95e0-eacb57ed8fca.png)

Menambahkan script pada `app.routing-module.ts`
![image](https://user-images.githubusercontent.com/62321033/88703107-7d5e6980-d136-11ea-8378-5182c1b87456.png)

-Membuat folder baru didalam folder `app` dengan nama entities_

Menambahkan script pada `mobile.entitiy.ts`
![image](https://user-images.githubusercontent.com/62321033/88703365-d29a7b00-d136-11ea-8385-e8dabd1ebaab.png)

**4. Tampilan Akhir**

Tampilan `Login`
![image](https://user-images.githubusercontent.com/62321033/88704275-0b871f80-d138-11ea-9f97-945646e63b65.png)

Tampilan `Index`
![image](https://user-images.githubusercontent.com/62321033/88706033-80f3ef80-d13a-11ea-93dc-bf29bc5bd8ea.png)

Tampilan `Add`
![image](https://user-images.githubusercontent.com/62321033/88706653-58202a00-d13b-11ea-8e32-3602c7e64897.png)
![image](https://user-images.githubusercontent.com/62321033/88706840-9d445c00-d13b-11ea-9d84-bbb50edd7254.png)

Tampilan `Edit`
![image](https://user-images.githubusercontent.com/62321033/88707239-2eb3ce00-d13c-11ea-9d59-97803d3aa6e3.png)
![image](https://user-images.githubusercontent.com/62321033/88707265-38d5cc80-d13c-11ea-8e1d-12f7819ece15.png)

Tampilan setelah di `Delete`
![image](https://user-images.githubusercontent.com/62321033/88707395-5f940300-d13c-11ea-835b-43b5b5dc55ff.png)



                                                                   صَدَقَ اللهُ اْلعَظِيْمُ 