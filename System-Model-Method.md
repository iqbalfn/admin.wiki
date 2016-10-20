Mengingat semua model harus extends dari `MY_Model`, maka secara otomatis juga semua model langsung bisa menggunakan methods di bawah:

1. [setTableIndex](#settableindexindex)
1. [avg](#avgfield)
   1. [avgBy](#avgbywhere_field-value-field)
   1. [avgByCond](#avgbycondcond-field)
1. count
   1. countBy
   1. countByCond
1. countGrouped
   1. countGroupedBy
   1. countGroupedByCond
1. create
1. create_batch
1. dec
   1. decBy
   1. decByCond
1. get
   1. getBy
   1. getByCond
1. inc
   1. incBy
   1. incByCond
1. max
   1. maxBy
   1. maxByCond
1. min
   1. minBy
   1. minByCond
1. remove
   1. removeBy
   1. removeByCond
1. set
   1. setBy
   1. setByCond
1. sum
   1. sumBy
   1. sumByCond
1. truncate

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