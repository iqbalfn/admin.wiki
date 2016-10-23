Controller adalah bagian yang menangani semua logic. Sangat dilarang menggunakan SQL query di dalam controller. Sebaiknya hindari juga penggunaan akses langsung ke database melalu controller seperti `$this->db->...`, gunakan model untuk keperluan seperti itu. Bagi proses/logic yang mungkin akan digunakan oleh lebih dari satu controller, sebaiknya buatkan library untuk itu.

## Struktur Controller Umum
Semua controller di engine CI Admin harus extends dari `MY_Controller`. Di bawah adalah struktur umum controller:
```PHP
<?php

if(!defined('BASEPATH'))
    die;

/**
 * The `Object` controller
 */
class Object extends MY_Controller
{

    function __construct(){
        parent::__construct();
    }

}
```

## Ketentuan Controller
Setiap controller harus mengikuti spesifikasi di bawah, dengan tujuan mensetarakan struktur controller agar satu developer dengan developer yang lain bisa saling mengerti cara baca controller yang ada.

Setiap tabel pada umumnya memiliki satu controller, tapi tidak selalu.

Nama controller yang menangani primary object harus bernama `Object` dan disimpan di `application/controller/admin/[nama object]/Object.php`. Contoh primary object adalah `post`, `product`, `movie`.
```
tabel    | controller | file
---------+------------+--------------------------------------------------
post     | Object     | application/controller/admin/post/Object.php
product  | Object     | application/controller/admin/product/Object.php
movie    | Object     | application/controller/admin/movie/Object.php
```
Nama controller yang menangani pendukung object harus bernama nama pendukungnya itu sendiri tanpa nama primary object. Contoh pendukung primary object adalah `post_category`, `post_tag`, `product_transaction`, `movie_series`.
```
tabel               | controller  | file
--------------------+-------------+------------------------------------------------------
post_category       | Category    | application/controller/admin/post/Category.php
post_tag            | Tag         | application/controller/admin/post/Tag.php
product_transaction | Transaction | application/controller/admin/product/Transaction.php
movie_series        | Series      | application/controller/admin/movie/Series.php
```

Jika pendukung object memiliki pendukung lagi, maka simpan pendukung object dengan nama `Object` di folder nama pendukung. Contohnya, untuk object `movie` yang memiliki object pendukung `movie_category`, dan `movie_series` sementara object `movie_series` memiliki pendukng lagi `movie_series_category`, maka penyimpanan file dan namanya menjadi seperti di bawah:
```
table                 | controller | file
----------------------+------------+---------------------------------------------------------
movie                 | Object     | application/controller/admin/movie/Object.php
movie_category        | Category   | application/controller/admin/movie/Category.php
movie_series          | Object     | application/controller/admin/movie/series/Object.php
movie_series_category | Category   | application/controller/admin/movie/series/Category.php
```

Contoh di atas hanya untuk tujuan pembelajaran, karena pada kenyataanya, object `movie_series_category` selalu sama dengan `movie_category`, sehingga keberadaan object pendukung `movie_series_category` bisa dihilangkan.

Ketentuan-ketentuan lainnya adalah:

1. Ikuti ketentuan berikut untuk penamaan controller:
   1. Diawali dengan kapital
   1. Selain karakter pertama, semuanya huruf kecil ( lowercase )
   1. Sangat disarankan untuk menghilangkan angka pada nama controller
1. Sebaiknya satu tabel ditangani oleh satu controller ( disarankan tapi tidak mutlak )
1. Controller harus extends dari `MY_Controller`.
1. Harus mendefinisikan magic method `__construct`.
1. Pada magic method `__construct`, setiap controller harus memanggil `parent::__construct();`.

## Loading Model

Jika controller ini berhubungan dengan model, maka load model dimana dia dibutuhkan, jika model tersebut dibutuhkan di semua router/method, maka load model tersebut di magic method `__construct`. Namai model yang terload dengan nama object yang mewakilinya, jika model yang di load adalah object pendukung, awali nama model tersebut dengan huruf pertama object yang diwakili dilanjutkan dengan nama pendukung object.
```
model                   | nama
------------------------+----------
Post_model              | Post
Postcategory_model      | PCategory
Postcategorychain_model | PCChain
```
Jika pada suatu ketentuan me-load model pendukung object yang akan bernama duplikat, tambahkan satu karaketer pada nama object atau pendukng object
```
model                      | nama
---------------------------+------------
Post_model                 | Post
Postcategory_model         | PCategory
Postcategorychain_model    | PCChain
Product_model              | Product
Productcategory_model      | PrCategory
Productcategorychain_model | PrCChain
```

```PHP
<?php

if(!defined('BASEPATH'))
    die;

/**
 * The `Object` controller
 */
class Object extends MY_Controller
{

    function __construct(){
        parent::__construct();

        $this->load->model('Post_model', 'Post');
        $this->load->model('Postcategory_model', 'PCategory');
        $this->load->model('Postcategorychain_model', 'PCChain');

        $this->load->model('Product_model', 'Product');
        $this->load->model('Productcategory_model', 'PrCategory');
        $this->load->model('Productcategorychain_model', 'PrCChain');
    }

}
```