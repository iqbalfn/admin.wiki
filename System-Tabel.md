Ini adalah struktur system database. Membahas tentang bagaimana seharusnya membuat tabel dan menamainya.

## Penamaan Tabel

Sangat disarankan membuat nama tabel yang mengikuti struktur di bawah, dengan tujuan konsistensi nama tabel dan membuat proses development lebih mudah bagi developer lain. Beberapa fitur di engine CI Admin juga memerlukan penamaan tabel yang tepat agar fitur tersebut bisa berjalan, contohnya [ObjectFormatter](Library-ObjectFormatter) dengan tabel `_chain`.

1. Harus huruf kecil.
1. Harus berbahasa ingris.
1. Harus mewakili object yang dia simpan.
1. Selalu diawali dengan huruf `a-z`.
1. Pemisah antar kata adalah '`_`' underscore.
   1. `user-session` harus ditulis dengan `user_session`.
   1. `post-categorychain` harus ditulis dengan `post_category_chain`.
1. Dua tabel yang memiliki hubungan `one-to-many` harus dihubungkan dengan tabel lain yang bernama `object1_object2_chain`.
   1. Tabel `movie` dengan `movie_category` dihubungkan dengan tabel `movie_category_chain`.
   1. Tabel `movie_series` dengan `movie_category` dihubungkan dengan `movie_series_category_chain`.
1. Tabel `chain` hanya digunakan untuk hubungan tabel `one-to-many`, sementar hubungan tabel `one-to-one` tidak perlu menggunakan tabel chain.

## Membuat Tabel

Beberapa ketentuan pembuatan tabel adalah sebagai berikut:

1. Nama primary key untuk tabel harus `id`, tidak diperbolehkan menamai primary key dengan nama lain seperti `user_id`, `movie_id`, `uid`, atau sejenisnya.
1. Harus memiliki kolom `created` dengan type `TIMESTAMP` dan nilai standar `CURRENT_TIMESTAMP`, dan HARUS dengan nama `created`. Tidak diperbolehkan menggunakan nama selain `created`.
1. Boleh miliki kolom `updated`, sebaiknya typenya `DATETIME` mengingat versi MySQL yang lama tidak memperbolehkan dua kolom dengan type `TIMESTAMP` di tabel yang sama.
1. Sebaiknya memiliki kolom `user` yang berisi user id yang membuat data tersebut.
1. Nama kolom sebaiknya singkat, tapi mendeskripsikan jelas tentang data yang disimpan.
1. Jika kolom tersebut berisi id tabel lain, maka sangat disarankan menggunakan nama kolom yang sama dengan nama tabel, juga memiliki type data yang sama dengan sumber data.
   1. Kolom yang berisi ID tabel `user` sebaiknya diberi nama `user`.
   1. Kolom yang berisi ID tabel `movie_category` sebaiknya diberi nama `movie_category`.
   1. Kolomg yang berisi ID tabel `user` dimana kolom tabel `user`.`id` adalah `BIGINT`, maka kolom ini juga harus `BIGINT`.
1. Semua kolom yang harus berisi nilai juga harus memiliki property `NOT NULL`.
1. Jika dalam satu tabel itu hanya boleh satu data yang sama, maka kolom tersebut harus memiliki property `UNIQUE`.
1. Selalu pertimbangkan penggunaan type kolom. Sangat dilarang menggunakan data type `BLOB`. Type kolom yang umum digunakan adalah:
   1. TINYINT, untuk kolom yang menyimpan angka dari -128 s/d -127. Juga digunakan untuk menyimpan data enum, contohnya `user`.`status`, `user_activity`.`type`.
   1. SMALLINT, untuk kolom yang menyimpan angka dari -32.768 s/d 32.767. Juga digunakan untuk tabel yang menyimpan data tahun.
   1. INTEGER, untuk kolom yang menyimpan angka dari -2.147.483.648 s/d 2.147.483.647
   1. BIGINT, untuk kolom yang menyimpan angka dari -9.223.372.036.854.775.808 s/d 9.223.372.036.854.775.807. Kolom ini juga digunakan untuk data yang aktif seperti `user_log`.`id`, `user_activity`.`id`. Atau data yang aktif bertambah tapi jarang sekali dihapus seperti `movie`.`id`, `news`.`id`.
   1. DATE, untuk kolom yang menyimpan hanya tanggal saya `YYYY-MM-DD`.
   1. DATETIME, untuk kolom yang menyimpan tanggal dengan jam `YYYY-MM-DD HH:II:SS`.
   1. VARCHAR(x), untuk menyimpan data teks yang jumlahnya bisa di prediksi, contohnya `password`, `image_url`.
   1. TEXT, untuk kolom yang menyimpan data teks yang jumlah nya susah di prediksi, seperti `post`.`content`, `description`.

Contoh SQL untuk membuat tabel:

```SQL
CREATE TABLE `user` (
    `id` BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        -- Kolomg dengan nama `id`, dan bukan `user_id`, atau `uid`.
    `name` VARCHAR(50) NOT NULL UNIQUE,
        -- NOT NULL. Kolom `name` tidak boleh kosong
        -- UNIQUE. Kolom `name` tidak boleh duplikat
    `created` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        -- Kolom `created` harus selalu ada.
);

CREATE TABLE `movie` (
    `id` BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `user` BIGINT NOT NULL,
        -- Menyimpan ID user yang membuat data movie.
        -- `user` karena kolom ini menyimpan ID tabel `user`.
        -- Nama kolom bukan `user_id`, `uid`.
        -- BIGINT karena kolom `id` di table `user` adalah BIGINT.
    `name` VARCHAR(100),
    `movie_series` BIGINT,
        -- `movie_series` karena menyimpan data id tabel `movie_series`.
    `status` TINYINT DEFAULT 1,
    `created` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Tabel _chain

Tabel `_chain` adalah tabel yang menghubungkan dua tabel dengan hubungan `one-to-many`, contohnya, saya punya tabel `movie`, dan saya punya tabel `movie_category`, mengingat setiap movie bisa memiliki lebih dari satu kategori, maka saya perlu penghubung antar kedua tabel, dan tabel tersebut adalah `movie_category_chain`.

Jika ada tabel lain yang juga menggunakan tabel milik orang lain dengan hubungan `one-to-many`, maka perlu juga membuat tabel chain. Contohnya saya punya tabel `movie_series`, dan sebelumnya saya sudah punya tabel `movie_category` yang mana seharusnya `movie_category` itu adalah milik tabel `movie`. Tapi karena data kategori untuk movie dan series selalu sama, saya bisa gunakan tabel yang sama. Untuk menghubungkan tabel `movie_series` dengan `movie_category`, saya akan membuatkan tabel baru dengan nama `movie_series_category_chain`.

Tapi lain lagi jika kasusnya `one-to-one`, contohnya, saya punya tabel `movie`, dan saya juga punya tabel `movie_series`, mengingat satu movie (episode) hanya boleh berada di satu series, saya tidak perlu membuatkan tabel `_chain` untuk penghubung kedua tabel.

Struktur tabel chain harus berbentuk seperti dibawah:

```
> DESC `movie_category_chain`;
+----------------+------------+------+-----+-------------------+----------------+
| Field          | Type       | Null | Key | Default           | Extra          |
+----------------+------------+------+-----+-------------------+----------------+
| id             | bigint(20) | NO   | PRI | NULL              | auto_increment |
| movie_category | int(11)    | NO   |     | NULL              |                |
| movie          | bigint(20) | NO   |     | NULL              |                |
| created        | timestamp  | NO   |     | CURRENT_TIMESTAMP |                |
+----------------+------------+------+-----+-------------------+----------------+
```

1. `id`. Biasanya `BIGINT`
2. `movie_category`. Nama kolom harus sama dengan nama tabel yang dia wakili.
3. `movie`. Nama kolom harus sama dengan nama tabel yang dia wakili.
4. `created`. Kolong yang selalu ada.

Dengan ketentuan di atas, maka bentuk query untuk pembuatan tabelnya kurang lebih seperti dibawah:

```SQL
CREATE TABLE `movie_category_chain` (
    `id` BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `movie_category` INTEGER NOT NULL,
    `movie` BIGINT NOT NULL,
    `created` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```