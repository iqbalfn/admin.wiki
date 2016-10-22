Model, adalah satu-satunya yang diperbolehkan berhubungan langsung dengan database. Sangat dilarang menggunkan direct query selain di Model. Akan lebih baik lagi jika tidak menggunakan SQL Query langsung bahkan di model, sangat disarankan menggunakan [Query Builder](http://www.codeigniter.com/user_guide/database/query_builder.html) milik CodeIgniter selama metode ini cukup.

## Struktur Model Umum
Semua model dalam engine CI Admin harus `extends` dari `MY_Model`. Di bawah ini adalah struktur umum model:

```php
<?php

if(!defined('BASEPATH'))
    die;

/**
 * The model of table `banner`
 */
class Banner_model extends MY_Model
{
    /**
     * Table name
     * @var string
     */
    public $table = 'banner';

    /**
     * Constructor
     */
    function __construct(){
        $this->load->database();
        parent::__construct();
    }
}
```
Model bisa di generasi dengan [alat ini](http://iqbalfn.com/tools/2016/10/19/ci-admin-model-generator.html) jika model yang dibuat memiliki bentuk standar seperti di atas.

Pada dasarnya, bentuk model di atas sudah memenuhi sebagian besar modul di engine CI Admin. [Method](System-Model-Method) yang diambil dari `MY_Model` sudah memenuhi hampir sebagian besar semua transaksi database.

## Ketentuan Model

Setiap model harus mengikuti spesifikasi di bawah, kesalahan dalam satu step mungkin akan merusak salah satu fungsi di library lain.

1. Nama model harus sama dengan nama table yang dia wakili. Dengan perubahan nama seperti di bawah:
   1. Diawali dengan kapital.
   1. Selain karakter pertama, semuanya huruf kecil ( lowercase ).
   1. Semua karakter selain `a-z`, `0-9` harus dihapus.
   1. Diakhiri dengan `_model`.
   1. Sangat disarankan untuk tidak menambahkan angka pada nama table dan model.
1. Satu model hanya mewakili satu table. Dengan kata lain, setiap table harus punya model.
1. Model harus extends dari `MY_Model`.
1. Harus mendefinisikan magic method `__construct`.
1. Pada magic method `__construct` setiap model harus memanggil `$this->load->database()` dan `parent::__construct()` secara berurutan.
1. Nama table yang diwakili harus disimpan di public property `table`.

Di bawah ini adalah contoh penamaan model berdasarkan table yang dia wakili:

```
table               | model                   | file
--------------------+-------------------------+-----------------------------
user                | User_model              | User_model.php
user_session        | Usersession_model       | Usersession_model.php
post_category_chain | Postcategorychain_model | Postcategorychain_model.php
```