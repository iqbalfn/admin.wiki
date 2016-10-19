Untuk saat ini, satu-satunya database yang didukung oleh system CI Admin hanya MySQL, sebaiknya gunakan MySQL 5.6.x agar sama dengan mesin yang digunkaan pada saat development project CI Admin.

Buatkan satu database MySQL, contoh sederhana dengan comment-line:

```mysql
$ mysql
CREATE DATABASE `project`;
exit;
```

Kemudian import schema database yang tersimpan di folder `_dev` dimana folder project berada.

```bash
$ mysql project < _dev/schema.sql
```

Ubah data seperlunya di `_dev/data.sql`. Di dalam file `_dev/data.sql` ada insert user pertama yaitu `root` dengan password `123456`. Untuk mengenerasi password baru, gunakan script PHP dibawah:

```php
<?php
$new_password = '123456';
$hash_password= password_hash($new_password, PASSWORD_DEFAULT);
echo $hash_password;
```

Gantikan nilai kolom `password` di file `_dev/data.sql`.

Kemudian lanjutkan dengan mengubah konfigurasi koneksi database di file `application/config/database.php`.