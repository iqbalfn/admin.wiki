Mengingat semua model harus extends dari `MY_Model`, maka secara otomatis semua model bisa menggunakan methods di bawah:

1. [setTableIndex](#settableindexindex)
1. [avg](#avgfield)
   1. [avgBy](#avgbywhere_field-value-field)
   1. [avgByCond](#avgbycondcond-field)
1. [count](#count)
   1. [countBy](#countbyfield-value)
   1. [countByCond](#countbycondcond-field)
1. [countGrouped](#countgroupedfield)
   1. [countGroupedBy](#countgroupedbywhere_field-field-value)
   1. [countGroupedByCond](#countgroupedbycondcond-field)
1. [create](#createrow)
1. [create_batch](#create_batchrow)
1. [dec](#decid-field-total1-update_fieldfalse)
   1. [decBy](#decbywhere_field-value-field-total1-update_fieldfalse)
   1. [decByCond](#decbycondcond-field-total1-update_fieldfalse)
1. [get](#getid-total1-page1-orderiddesc)
   1. [getBy](#getbyfield-value-total1-page1-orderiddesc)
   1. [getByCond](#getbycondcond-total1-page1-orderiddesc)
1. [inc](#incid-field-total1-update_fieldfalse)
   1. [incBy](#incbywhere_field-value-field-total1-update_fieldfalse)
   1. [incByCond](#incbycondcond-field-total1-update_fieldfalse)
1. [max](#maxfield)
   1. [maxBy](#maxbywhere_field-value-field)
   1. [maxByCond](#maxbycondcond-field)
1. [min](#minfield)
   1. [minBy](#minbywhere_field-value-field)
   1. [minByCond](#minbycondcond-field)
1. [remove](#removeid)
   1. [removeBy](#removebyfield-value)
   1. [removeByCond](#removebycondcond)
1. [set](#setid-fields)
   1. [setBy](#setbyfield-value-fields)
   1. [setByCond](#setbycondcond-fields)
1. [sum](#sumfield)
   1. [sumBy](#sumbywhere_field-value-field)
   1. [sumByCond](#sumbycondcond-field)
1. [truncate](#truncate)

Beberapa referensi tambahan untuk Model adalah:

1. [SQL Condition](#sql-condition)

## setTableIndex($index)
```
PARAMETER
    $index Integer Index tabel yang akan digunakan
```

Method ini digunakan hanya jika model berkomunikasi dengan indexed table. Contohnya, table `lyric` dipecah menjadi 9 tabel sehingga tabelnya menjadi `lyric_1`, `lyric_2`, ... `lyric_9`. [Controller](System-Controller) mungkin perlu memanggil method ini sebelum melakukan query sesungguhnya.

```
more information about this method will be ready soon
```

## avg($field)
```
PARAMETER
    $field String Nama kolom yang akan dijumlahkan dan dirata-ratakan
RETURN
    Integer rata-rata nilai kolom, atau false jika gagal.
```

Mengambil nilai rata-rata untuk suatu kolom untuk semua data yang ada.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->avg('view');
        // SELECT AVG(`view`) AS `view` FROM `post_trending`
    }
}
```

## avgBy($where_field, $value, $field)
```
PARAMETER
    $where_field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String Nama kolom yang akan dijumlahkan dan dirata-ratakan
RETURN
    Integer rata-rata nilai kolom, atau false jika gagal.
```

Mengambil nilai rata-rata untuk suatu kolom dimana nilai dari kolom yang lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->avgBy('category', 8, 'view');
        // SELECT AVG(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->avgBy('category', array(8,9), 'view');
        // SELECT AVG(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## avgByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String Nama kolom yang akan dijumlahkan dan dirata-ratakan
RETURN
    Integer rata-rata nilai kolom, atau false jika gagal.
```
Mengambil nilai rata-rata untuk suatu kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->avgByCond($cond, 'view');
        // SELECT AVG(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## count()
```
RETURN
    Integer total baris, atau false jika gagal.
```

Menghitung jumlah baris pada tabel.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->count();
        // SELECT COUNT(*) AS `numrows` FROM `post_trending`
    }
}
```

## countBy($field, $value)
```
PARAMETER
    $field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
RETURN
    Integer jumlah baris, atau false jika gagal.
```

Menghitung jumlah baris dimana nilai dari kolom lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->countBy('category', 8);
        // SELECT COUNT(*) AS `numrows`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8


        $result = $this->PTrending->countBy('category', array(8,9));
        // SELECT COUNT(*) AS `numrows`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)

    }
}
```

## countByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
RETURN
    Integer jumlah baris, atau false jika gagal.
```
Menghitung jumlah baris dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->countByCond($cond);
        // SELECT COUNT(*) AS `numrows`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)

    }
}
```

## countGrouped($field)
```
PARAMETER
    $field String kolom yang dijadikan key untuk grouping
RETURN
    Integer total baris per grup kolom, atau false jika gagal.
```

Menghitung jumlah baris per grup kolom pada tabel.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->countGrouped('category');
        // SELECT `category`, COUNT(*) AS total 
        //  FROM `post_trending` 
        //  GROUP BY `category`
    }
}
```

## countGroupedBy($where_field, $field, $value)
```
PARAMETER
    $where_field String name kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String kolom yang dijadikan key untuk grouping
RETURN
    Integer total baris per grup kolom, atau false jika gagal.
```

Menghitung jumlah baris per grup kolom dimana nilai dari kolom lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->countGroupedBy('tag', 8, 'category');
        // SELECT `category`, COUNT(*) AS total
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //  GROUP BY `category`

        $result = $this->PTrending->countGroupedBy('tag', array(8,9), 'category');
        // SELECT `category`, COUNT(*) AS total
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
        //  GROUP BY `category`
    }
}
```

## countGroupedByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String kolom yang dijadikan key untuk grouping
RETURN
    Integer total baris per grup kolom, atau false jika gagal.
```
Menghitung jumlah baris per grup kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->countGroupedByCond($cond, 'post');
        // SELECT `post`, COUNT(*) AS total
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)
        //  GROUP BY `post`

    }
}
```

## create($row)
```
PARAMETER
    $row Array|Object data baris baru yang ingin ditambah
RETURN
    Integer baris baru ID jika berhasil, false jika gagal
```
Menambahkan satu data ke tabel.

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        
        $row = array(
            'post' => 1,
            'category' => 2,
            'tag' => 6,
            'view' => 12000
        );

        $row_id = $this->PTrending->create($row);
        // INSERT INTO `post_trending` (`post`, `category`, `tag`, `view`)
        //  VALUES (1, 2, 6, 12000)
    }
}
```

## create_batch($row)
```
PARAMETER
    $rows Array|Object data baris baru yang ingin ditambah
RETURN
    Boolean true jika berhasil, false jika gagal
```
Menambahkan beberapa data baru ke tabel.

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        
        $rows = array(
            array(
                'post' => 1,
                'category' => 2,
                'tag' => 6,
                'view' => 12000
            ),
            array(
                'post' => 2,
                'category' => 2,
                'tag' => 6,
                'view' => 12000
            )
        );

        $row_id = $this->PTrending->create_batch($rows);
        // INSERT INTO `post_trending` (`category`, `post`, `tag`, `view`)
        //  VALUES 
        //      (2,1,6,12000),
        //      (2,2,6,12000)
    }
}
```

## dec($id, $field, $total=1, $update_field=false)
```
PARAMETER
    $id Integer id baris yang ingin di update 
    $field String name kolom yang akan dikurangi
    $total Integer total angka dikurangi
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Mengurangi nilai suatu kolom tabel berdasarkan id.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->dec(1, 'view');
        // UPDATE `post_trending` SET view = view-1
        //  WHERE `post_trending`.`id` = 1
    }
}
```

## decBy($where_field, $value, $field, $total=1, $update_field=false)
```
PARAMETER
    $where_field String name kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String name kolom yang akan dikurangi
    $total Integer total angka dikurangi
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Mengurangi nilai suatu kolom tabel dimana nilai kolom lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->decBy('tag', 8, 'view', 2);
        // UPDATE `post_trending` SET view = view-2
        //  WHERE `post_trending`.`tag` = 8

        $result = $this->PTrending->decBy('tag', array(8,9), 'view', 3, true);
        // UPDATE `post_trending` SET view = view-3, `updated` = '2016-10-21 10:21:28'
        //  WHERE `post_trending`.`tag` IN(8, 9)
    }
}
```

## decByCond($cond, $field, $total=1, $update_field=false)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String name kolom yang akan dikurangi
    $total Integer total angka dikurangi
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Mengurangi nilai suatu kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->decByCond($cond, 'view');
        // UPDATE `post_trending` SET view = view-1
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)

    }
}
```

## get($id, $total=1, $page=1, $order=['id'=>'DESC'])
```
PARAMETER
    $id Integer|Array id baris
    $total Integer Total baris yang ingin di ambil
        true untuk mengambil semua baris
        false jika hanya ingin mengambil satu baris
    $page Integer Halaman untuk pagination, false atau 1 untuk halaman 1.
    $order Array kondisi pengurutan baris
RETURN
    Object jika total adalah false atau 1,
    Array jika total adalah true atau lebih dari 1
    Boolean false jika tidak menemukan data.
```

Mengambil data dari tabel berdasarkan id.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        /**
         * Mengambil satu baris dengan id 1
         */
        $result = $this->PTrending->get(1);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`id` = 1
        //  ORDER BY `id` DESC
        //  LIMIT 1
        //

        deb($result);
        // stdClass Object
        //  (
        //      [id] => 1
        //      [post] => 1
        //      [tag] => 6
        //      [category] => 2
        //      [view] => 11999
        //      [created] => 2016-10-21 09:55:26
        //  )

        /**
         * Mengambil semua baris dengan id 1 atau 2.
         */
        $result = $this->PTrending->get([1,2], true);
        //  SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`id` IN(1, 2)
        //  ORDER BY `id` DESC

        deb($result);
        // Array
        //  (
        //      [0] => stdClass Object
        //          (
        //              [id] => 2
        //              [post] => 1
        //              [tag] => 6
        //              [category] => 2
        //              [view] => 12000
        //              [created] => 2016-10-21 09:59:51
        //          )
        //
        //      [1] => stdClass Object
        //          (
        //              [id] => 1
        //              [post] => 1
        //              [tag] => 6
        //              [category] => 2
        //              [view] => 11999
        //              [created] => 2016-10-21 09:55:26
        //          )
        //  )

    }
}
```

## getBy($field, $value, $total=1, $page=1, $order=['id'=>'DESC'])
```
PARAMETER
    $field String name kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $total Integer Total baris yang ingin di ambil
        true untuk mengambil semua baris
        false jika hanya ingin mengambil satu baris
    $page Integer Halaman untuk pagination, false atau 1 untuk halaman 1.
    $order Array kondisi pengurutan baris
    
RETURN
    Object jika total adalah false atau 1,
    Array jika total adalah true atau lebih dari 1
    Boolean false jika tidak menemukan data.
```

Mengambil data dari tabel dimana nilai kolom lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->getBy('tag', 8, 2);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`tag` = 8
        //  ORDER BY `id` DESC
        //  LIMIT 2

        $result = $this->PTrending->getBy('tag', array(8,9), 3);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`tag` IN(8, 9)
        //  ORDER BY `id` DESC
        //  LIMIT 3

        $ids = array(8,9,10,11,12);
        $result = $this->PTrending->getBy('tag', $ids, 3, 2);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`tag` IN(8, 9, 10, 11, 12)
        //  ORDER BY `id` DESC
        //  LIMIT 3, 3

        $result = $this->PTrending->getBy('tag', $ids, 3, 2, ['view'=>'DESC']);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`tag` IN(8, 9, 10, 11, 12)
        //  ORDER BY `view` DESC
        //  LIMIT 3, 3

        $ords = array(
            'category' => 'ASC',
            'view' => 'DESC'
        );
        $result = $this->PTrending->getBy('tag', $ids, 3, 2, $ords);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`tag` IN(8, 9, 10, 11, 12)
        //  ORDER BY `category` ASC, `view` DESC
        //  LIMIT 3, 3
    }
}
```

## getByCond($cond, $total=1, $page=1, $order=['id'=>'DESC'])
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $total Integer Total baris yang ingin di ambil
        true untuk mengambil semua baris
        false jika hanya ingin mengambil satu baris
    $page Integer Halaman untuk pagination, false atau 1 untuk halaman 1.
    $order Array kondisi pengurutan baris
RETURN
    Object jika total adalah false atau 1,
    Array jika total adalah true atau lebih dari 1
    Boolean false jika tidak menemukan data.
```

Mengambil data dari tabel dengan [SQL Condition](#sql-condition).
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->getByCond($cond, 2, 2);
        // SELECT *
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)
        //  ORDER BY `id` DESC
        //  LIMIT 2, 2
    }
}
```

## inc($id, $field, $total=1, $update_field=false)
```
PARAMETER
    $id Integer id baris yang ingin di update 
    $field String name kolom yang akan ditambah
    $total Integer total angka ditambah
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menambah nilai suatu kolom tabel berdasarkan id.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->inc(1, 'view');
        // UPDATE `post_trending` SET view = view+1
        //  WHERE `post_trending`.`id` = 1
    }
}
```

## incBy($where_field, $value, $field, $total=1, $update_field=false)
```
PARAMETER
    $where_field String name kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String name kolom yang akan ditambah
    $total Integer total angka ditambah
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menambah nilai suatu kolom tabel dimana nilai kolom lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->incBy('tag', 8, 'view', 2);
        // UPDATE `post_trending` SET view = view+2
        //  WHERE `post_trending`.`tag` = 8

        $result = $this->PTrending->incBy('tag', array(8,9), 'view', 3, true);
        // UPDATE `post_trending` SET view = view+3, `updated` = '2016-10-21 10:21:28'
        //  WHERE `post_trending`.`tag` IN(8, 9)
    }
}
```

## incByCond($cond, $field, $total=1, $update_field=false)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String name kolom yang akan ditambah
    $total Integer total angka ditambah
    $update_field Boolean ubah juga kolom `updated`.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menambah nilai suatu kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->incByCond($cond, 'view');
        // UPDATE `post_trending` SET view = view+1
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)

    }
}
```

## max($field)
```
PARAMETER
    $field String Nama kolom yang akan dibandingkan
RETURN
    Integer nilai tertinggi dalam suatu kolom, atau false jika gagal.
```

Membandingkan dan mengambil nilai tertinggi untuk suatu kolom untuk semua data yang ada.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->max('view');
        // SELECT MAX(`view`) AS `view` FROM `post_trending`
    }
}
```

## maxBy($where_field, $value, $field)
```
PARAMETER
    $where_field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String Nama kolom yang akan dibandingkan
RETURN
    Integer nilai tertinggi dalam suatu kolom, atau false jika gagal.
```

Mengambil nilai tertinggi untuk suatu kolom dimana nilai dari kolom yang lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->maxBy('category', 8, 'view');
        // SELECT MAX(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->maxBy('category', array(8,9), 'view');
        // SELECT MAX(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## maxByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String Nama kolom yang akan dijumlahkan dan dirata-ratakan
RETURN
    Integer nilai tertinggi dalam suatu kolom, atau false jika gagal.
```
Mengambil nilai tertinggi untuk suatu kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->maxByCond($cond, 'view');
        // SELECT MAX(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //  AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## min($field)
```
PARAMETER
    $field String Nama kolom yang akan dibandingkan
RETURN
    Integer nilai terendah dalam suatu kolom, atau false jika gagal.
```

Membandingkan dan mengambil nilai terendah untuk suatu kolom untuk semua data yang ada.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->min('view');
        // SELECT MIN(`view`) AS `view` FROM `post_trending`
    }
}
```

## minBy($where_field, $value, $field)
```
PARAMETER
    $where_field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String Nama kolom yang akan dibandingkan
RETURN
    Integer nilai terendah dalam suatu kolom, atau false jika gagal.
```

Mengambil nilai terendah untuk suatu kolom dimana nilai dari kolom yang lain ditentukan.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->minBy('category', 8, 'view');
        // SELECT MIN(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->minBy('category', array(8,9), 'view');
        // SELECT MIN(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## minByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String Nama kolom yang akan dijumlahkan dan dirata-ratakan
RETURN
    Integer nilai terendah dalam suatu kolom, atau false jika gagal.
```
Mengambil nilai terendah untuk suatu kolom dengan [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->minByCond($cond, 'view');
        // SELECT MIN(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //  AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## remove($id)
```
PARAMETER
    $id Integer|Array ID kolom yang akan dihapus
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menghapus semua baris dengan id `$id`.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->remove('view');
        // DELETE FROM `post_trending` WHERE `post_trending`.`id` = 'view'
    }
}
```

## removeBy($field, $value)
```
PARAMETER
    $field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menghapus semua baris ditentukan oleh nilai suatu kolom
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->removeBy('category', 8);
        // DELETE FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->removeBy('category', array(8,9));
        // DELETE FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## removeByCond($cond)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
RETURN
    Boolean true jika berhasil, false jika gagal
```

Menghapus semua baris yang memenuhi kriteria [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->removeByCond($cond);
        // DELETE FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //  AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## set($id, $fields)
```
PARAMETER
    $id Integer|Array ID kolom yang akan diupdate
    $fields Array kolom-value pair data yang akan diupdate.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Meng-update semua baris dengan id `$id` dengan data yang baru sesuai dengan `$fields`.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $new_data = array(
            'view' => 1
        );
        $result = $this->PTrending->set(1, $new_data);
        // UPDATE `post_trending` SET `view` = 1 WHERE `post_trending`.`id` = 1
    }
}
```

## setBy($field, $value, $fields)
```
PARAMETER
    $field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $fields Array kolom-value pair data yang akan diupdate.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Mengupdate semua baris dengan data dari `$fields` yang mana nilai suatu kolom ditentukan
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $new_data = array(
            'view' => 12
        );

        $result = $this->PTrending->setBy('category', 8, $new_data);
        // UPDATE `post_trending` SET `view` = 12
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->setBy('category', array(8,9), $new_data);
        // UPDATE `post_trending` SET `view` = 12
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## setByCond($cond, $fields)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $fields Array kolom-value pair data yang akan diupdate.
RETURN
    Boolean true jika berhasil, false jika gagal
```

Meng-update semua baris yang memenuhi kriteria [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );
        $new_data = array(
            'view' => 11
        );

        $result = $this->PTrending->setByCond($cond, $new_data);
        // UPDATE `post_trending` SET `view` = 11
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## sum($field)
```
PARAMETER
    $field String kolom yang akan dijumlahkan
RETURN
    Integer hasil perjumlahan atau false jika gagal
```

Menjumlahkan nilai suatu kolom untuk semua baris.
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->sum('view');
        // SELECT SUM(`view`) AS `view` FROM `post_trending`
    }
}
```

## sumBy($where_field, $value, $field)
```
PARAMETER
    $where_field String Nama kolom untuk difilter.
    $value String|Integer|Array Nilai kolom untuk pem-filter.
    $field String kolom yang akan dijumlahkan
RETURN
    Integer hasil perjumlahan atau false jika gagal
```

Menjumlahkan nilai suatu kolom yang mana nilai suatu kolom ditentukan
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $result = $this->PTrending->sumBy('category', 8, 'view');
        // SELECT SUM(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8

        $result = $this->PTrending->sumBy('category', array(8,9), 'view');
        // SELECT SUM(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` IN(8, 9)
    }
}
```

## sumByCond($cond, $field)
```
PARAMETER
    $cond Array daftar kondisi where untuk memfilter data
    $field String kolom yang akan dijumlahkan
RETURN
    Integer hasil perjumlahan atau false jika gagal
```

Menjumlahkan nilai suatu kolom yang memenuhi kriteria [SQL Condition](#sql-condition).

```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');

        $cond = array(
            'category' => 8,
            'tag' => array(9,10)
        );

        $result = $this->PTrending->sumByCond($cond, 'view');
        // SELECT SUM(`view`) AS `view`
        //  FROM `post_trending`
        //  WHERE `post_trending`.`category` = 8
        //    AND `post_trending`.`tag` IN(9, 10)
    }
}
```

## truncate()
```
RETURN
    Boolean true jika berhasil, false jika gagal
```

Mengosongkan/mereset tabel dan nilai auto-increment-nya
```PHP
// controller
class Product extends MY_Contrller
{
    ...
    public function index(){
        $this->load->model('Posttrending_model', 'PTrending');
        $result = $this->PTrending->truncate();
        // TRUNCATE `post_trending`
    }
}
```

## SQL Condition
Ketika menjalankan perintah-perintah yang diakhiri dengan `...ByCond`, seperti `getByCond`,
`setByCond`, dan lainya, diharapkan parameter pertama adalah `field` => `value` pair
yang akan digunakan sebagai dasar pembentukan query `WHERE`.

Contoh sederhana:

```PHP
$cond = array(
    'id' => 1,
    'name' => 'movie'
);
// WHERE `table`.`id` = 1 AND `table`.`name` = 'movie'
```

Pada contoh di atas terlihat standar array akan diubah menjadi `WHERE` dengan hubungan `AND`,
dimana array key diubah menjadi nama kolom, dan nilai array diubah menjadi nilai
pembanding. Dalam konversi seperti ini, `=` ( sama dengan ) selalu digunakan untuk pembanding.

Jika nilai dari suatu kolom lebih dari satu, maka simpan nilai tersebut di dalam
suatu array:

```PHP
$cond = array(
    'id' => array( 1, 2, 3 )
);
// WHERE `table`.`id` IN(1, 2, 3)
```

Jika pembanding antara kolom dengan nilai bukan `=` ( sama dengan ), maka nilai
dari array harus dalam format `object`. Beberapa pembanding yang dikenal adalah
`>`, `<`, `!=`, `=`, `>=`, `<=`, `LIKE`, `NOT LIKE`, `IN`, dan `NOT IN`. Jika ingin
menggunakan pembanding seperti ini, maka gunakan object sebagai nilai array:

```PHP
$cond = array(
    'id' => (object)array('>', 1)
);
// WHERE `table`.`id` > 1

$cond = array(
    'id' => (object)array('<', 10)
);
// WHERE `table`.`id` < 10

$cond = array(
    'name' => (object)array('LIKE', 'lorem')
);
// WHERE `table`.`category` LIKE '%lorem%' ESCAPE '!'

$cond = array(
    'id' => (object)array('NOT IN', array(1,2,3))
);
// WHERE `table`.`id` NOT IN(1, 2, 3)
```