Semua config file disimpan di `application/config/object_formatter`.php`. Disimpan dalam format array dimana nama key arraynya adalah nama tabel yang diwakili. Contohnya, untuk formatter tabel `user` diberi nama formatter `user`, dan masing-masing kolom tabel juga menjadi sub-name array. Pun memungkinkan menambah kolom baru yang tidak didefinisikan di tabel.
```PHP
<?php
$config['object_formatter'] = array(
    'user' => array(
        'name'     => 'text',
        'password' => 'delete',
        'page'     => 'join(/user/|$name)'
    )
);
```
Ini adalah type formatter lengkap yang dikenali sampai saat ini.

1. [boolean](#boolean)
1. [chain](#chaintabletable_chain)
1. [date](#date)
1. [delete](#delete)
1. [embed](#embed)
1. [enum](#enum)
1. [integer](#integer)
1. [join](#joinoptions)
1. [location](#location)
1. [media](#media)
1. [media-list](#media-list)
1. [member](#membermember_table)
1. [parent](#parenttable)
1. [partial](#partialtable)
1. [string](#string)
1. [text](#text)

## boolean
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'featured' => 'boolean'
    )
);
```
Formatter yang bertugas mengubah nilai MySQL menjadi `boolean` PHP. Ada beberapa kondisi nilai property yang akan diubah menjadi false, yaitu `0, '0', 'no', 'false', false, null`. Integer 0 dan string 0 akan tetap diubah menjadi false, begitu juga teks false dan boolean false akan tetap diubah menjadi false. Selain dari nilai itu akan bernilai true.

## @chain[table,table_chain]
```
PARAMETER
    table String Tabel dimana details object disimpan.
    table_chain String Tabel penghubung antar object. Optional.
```
```PHP
$config['object_formatter'] = array(
    'movie' => array(
        'actor' => '@chain[movie_cast,movie_actor_chain]',
        'category' => '@chain[movie_category]'
    )
);
```
Formatter yang bertugas mengisi data property dengan array dimana data tersebut diambil dari [tabel chain](System-Tabel#tabel-_chain) sebagai penghubung antar object satu dengan object yang lain melalui tabel chain. Sebagai contoh, movie punya tabel dengan nama `movie`, dan movie category punya tabel dengan nama `movie_category`. Mengingat satu movie bisa memiliki lebih dari satu category, maka dibuatlah tabel `movie_category_chain` sebagai penghubung kedua object. Formatter `@chain` bertugas mencari koneksi antar kedua object dan mengisinya di property ini.

Jika parameter `$table_chain` tidak diisi, maka formatter mengharapkan tabel penghubung adalah `$tabel` + `_chain`, atau pada contoh property `category` di atas, tabel penghubung diharapkan `movie_category_chain`.

```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->id = 45;

        // sekarang format object dengan nilai config sebelumnya
        $object = $this->formatter->movie($object);
        
        deb($object);
        // stdClass Object
        // (
        //     [id] => 45
        //     ...
        //     [actor] => Array
        //         (
        //             [0] => stdClass Object
        //                 (
        //                     [id] => 220
        //                     [name] => Ellen Page
        //                     ...
        //                 )
        // 
        //             [1] => stdClass Object
        //                 (
        //                     [id] => 219
        //                     [name] => Joseph Gordon-Levitt
        //                     ...
        //                 )
        //             ...
        //         )
        // 
        //     [category] => Array
        //         (
        //             [0] => stdClass Object
        //                 (
        //                     [id] => 10
        //                     [name] => Thriller
        //                     ...
        //                 )
        // 
        //             [1] => stdClass Object
        //                 (
        //                     [id] => 7
        //                     [name] => Sci-Fi
        //                     ...
        //                 )
        //             ...
        //         )
        //     ...
        // )

    }
}
```

Perhatikan bahwa property yang dimiliki movie di atas hanya `id`. Selebihnya diambil dari tabel `chain`. Untuk mempermudah pemahaman tentang formatter chain, sebaiknya pahami terlebih dulu konsep [tabel chain](System-Tabel#tabel-_chain), dan di bawah ini adalah bagaimana kira-kira isi dari tabel masing-masing object.
```
mysql> SELECT * FROM `movie`;
+----+----------------+---------------------+
| id | name           | created             |
+----+----------------+---------------------+
| 45 | Inception      | 2016-06-23 15:50:00 |
| 46 | Cidade de Deus | 2016-06-23 15:50:00 |
+----+----------------+---------------------+
2 rows in set (0.00 sec)

mysql> SELECT * FROM `movie_cast`;
+-----+----------------------+---------------------+
| id  | name                 | created             |
+-----+----------------------+---------------------+
| 219 | Joseph Gordon-Levitt | 2016-10-05 09:21:18 |
| 220 | Ellen Page           | 2016-10-05 09:21:18 |
| 230 | Ben Burtt            | 2016-10-05 09:21:40 |
+-----+----------------------+---------------------+
3 rows in set (0.00 sec)

mysql> SELECT * FROM `movie_actor_chain`;
+-----+------------+-------+---------------------+
| id  | movie_cast | movie | created             |
+-----+------------+-------+---------------------+
| 134 |        219 |    45 | 2016-10-05 09:21:20 |
| 135 |        220 |    45 | 2016-10-05 09:21:20 |
| 136 |        221 |    46 | 2016-10-05 09:21:27 |
| 137 |        222 |    46 | 2016-10-05 09:21:27 |
| 138 |        223 |    46 | 2016-10-05 09:21:27 |
+-----+------------+-------+---------------------+
6 rows in set (0.01 sec)

mysql> SELECT * FROM `movie_category`;
+----+----------+---------------------+
| id | name     | created             |
+----+----------+---------------------+
|  6 | Family   | 2016-10-05 09:16:47 |
|  7 | Sci-Fi   | 2016-10-05 09:16:47 |
| 10 | Thriller | 2016-10-05 09:16:59 |
+----+----------+---------------------+
3 rows in set (0.00 sec)

mysql> SELECT * FROM `movie_category_chain`;
+-----+----------------+-------+---------------------+
| id  | movie_category | movie | created             |
+-----+----------------+-------+---------------------+
| 143 |              2 |    45 | 2016-10-05 09:21:20 |
| 144 |              3 |    45 | 2016-10-05 09:21:20 |
| 145 |              7 |    45 | 2016-10-05 09:21:20 |
| 146 |             10 |    45 | 2016-10-05 09:21:20 |
| 147 |             12 |    46 | 2016-10-05 09:21:27 |
| 148 |              5 |    46 | 2016-10-05 09:21:27 |
+-----+----------------+-------+---------------------+
6 rows in set (0.01 sec)
```

## date
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'created' => 'date'
    )
);
```
Formatter untuk mengubah data `DATE`, `DATETIME`, atau `TIMESTAMP` MySQL menjadi object date ( `objDate` ) yang memiliki method `format` untuk memformat date dengan cara PHP.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->created = '2016-10-26 13:11:12';

        // sekarang format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->created;
        // 2016-10-26 13:11:12
        
        echo $object->created->format('M d, Y H:i');
        // Oct 26, 2016 13:11
    }
}
```

## delete
```PHP
$config['object_formatter'] = array(
    'user' => array(
        'password' => 'delete'
    )
);
```
Formatter untuk menghapus property dari object. Ketika ingin mengirimkan object ke view atau API, mungkin akan lebih baik jika menghapus data-data yang bersifat sensitif seperti password. Dengan formatter ini, property `password` akan dihapus dari object `user`.

## embed
```PHP
$config['object_formatter'] = array(
    'my_video' => array(
        'video' => 'embed'
    )
);
```
Adalah formatter yang akan berusaha mengubah isi property video dari `post` menjadi bentuk embed yang bisa langsung ditempel di HTML. Lihat contoh di bawah untuk lebih memahami formatter ini:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->video = 'https://www.youtube.com/watch?v=hJrzKd4DHo0';

        // sekarang format object dengan nilai config sebelumnya
        $object = $this->formatter->my_video($object);
        
        echo $object->video;
        // <iframe width="560" height="314" src="https://www.youtube.com/embed/hJrzKd4DHo0" allowFullscreen="1"></iframe>
    }
}
```
Nilai property `video` yang sebelumnya hanyalah URL ke youtube, sekarang dikonversi menjadi HTML iframe yang bisa langsung diprint di template. Beberapa vendor yang didukung sampai saat ini adalah:

1. dailymail
1. dailymotion
1. facebook
1. liveleak
1. vid.me
1. vidio
1. vimeo
1. youtube

## enum
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'status' => 'enum'
    )
);
```
Adalah formatter yang akan mengubah nilai property menjadi object enum ( `objEnum` ). Dimana [data enum](Library-SiteEnum) diambil dari tabel `site_enum` dengan `group` nama object ditambah nama property. Pada kasus ini, nilai enum diambil dengan `group` `my_post.status`.

```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->status = 1;
        
        // format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->status;
        // Draft
        
        echo $object->satus->value;
        // 1
        
        echo $object->satus->label;
        // Draft
    }
}
```

## integer
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'amount' => 'integer'
    )
);
```
Mengkonversi nilai property menjadi integer. Ini adalah alternative untuk `$object->property = (int)$object->property`.

## join(options)
```PHP
$config['object_formatter'] = array(
    'user' => array(
        'page' => 'join(/user/|$name)'
    )
);
```
Berfungsi untuk menggabungkan beberapa teks atau property object yang dipisahkan oleh `|`. Pada contoh di atas, object `user` akan memiliki property `page` yang mana property ini diambil dari penggabungan string `/user/` dan property `name`. Setiap bagian yang diawali dengan `$` akan diambil dari property object. Pada contoh di bawah adalah contoh penggabungan property `first_name`, spasi, dan `last_name` untuk menghasilkan `fullname`. Perhatikan bawha kedua options diawali dengan `$`.
```PHP
$config['object_formatter'] = array(
    'user' => array(
        'fullname' => 'join($first_name|$last_name)'
    )
);
```

## location
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'position' => 'location'
    )
);
```
Adalah formatter untuk memecah isi dari property berdasarkan koman dan menjadikannya object yang memiliki property `latitude` dan `longitude`. Formatter ini bisa bejalan hanya jika isi dari property adalah benar-benar hanya dan hanya dua bagian.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->position = "-6.249782, 106.872234";

        // format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->position->latitude;
        // -6.249782
        
        echo $object->position->longitude;
        // 106.872234
    }
}
```

## media
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'cover' => 'media'
    )
);
```
Mengubah nilai property menjadi object media ( `objMedia` ). Nilai property ini nantinya menjadi suatu object yang jika di-`echo` akan menghasilkan string yang sama dengan nilai awalnya. Tapi miliki beberapa property tambahan untuk mempermudah proses di template:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->cover = "/media/aa/bb/cc/aabbccddeeffgghhiijjkk.jpg";

        // format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->cover;
        // http://[HOSTNAME]/media/aa/bb/cc/aabbccddeeffgghhiijjkk.jpg

        // Mengambil URL media ukuran lebar 100.
        echo $object->cover->_100x;
        // http://[HOSTNAME]/media/aa/bb/cc/aabbccddeeffgghhiijjkk_100x.jpg

        // Mengambil URL media ukuran tinggi 100.
        echo $object->cover->_x100;
        // http://[HOSTNAME]/media/aa/bb/cc/aabbccddeeffgghhiijjkk_x100.jpg
        
        // Mengambil URL media ukuran lebar 100 dan tinggi 75
        echo $object->cover->_100x75;
        // http://[HOSTNAME]/media/aa/bb/cc/aabbccddeeffgghhiijjkk_100x75.jpg
    }
}
```
Perlu diketahui bahwa ketika property ini diformat, HOSTNAME secara otomatis ditambahkan. Isi HOSTNAME diambil dari [site params](Library-SiteParams) dengan nama `media_host` atau jika tidak didefinisikan, maka diambil dari config `base_url` ( `config_item('base_url')` ).
System akan meresize gambar jika gambar yang diminta tidak ditemukan.

## media-list
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'images' => 'media-list'
    )
);
```
Sama seperti formatter `media`. Hanya saja untuk formatter ini, diharapkan isi dari property `images` adalah koleksi media-media yang dipisahkan dengan `,` koma. Isi property ini dipisahkan dengan koma dan masing-masing konten diubah menjadi object media ( `objMedia` ).

## @member[member_table]
```
PARAMETER
    table String Nama table penghubung antar user dengan grup nya.
```
```PHP
$config['object_formatter'] = array(
    'community' => array(
        'status' => '@member[community_member]'
    )
);
```

Formatter yang bertugas melihat koneksi user yang sedang login dengan tabel yang lain. Sebagai contoh, tabel `community` berisi daftar komunitas, dan tabel `community_member` berisi daftar orang-orang yang ada didalam komunitas tersebut. Formatter ini mencari koneksi user yang sedang login pada suatu kumpulan komunitas.

Contoh di bawah adalah daftar tabel yang kita miliki:

```
mysql> DESC `community`;
+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| name  | varchar(50) | YES  |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+

mysql> DESC `community_member`;
+-----------+---------+------+-----+---------+----------------+
| Field     | Type    | Null | Key | Default | Extra          |
+-----------+---------+------+-----+---------+----------------+
| id        | int(11) | NO   | PRI | NULL    | auto_increment |
| user      | int(11) | YES  |     | NULL    |                |
| community | int(11) | YES  |     | NULL    |                |
+-----------+---------+------+-----+---------+----------------+
```

Pada masing-masing tabel, kita memiliki data seperti di bawah:

```
mysql> SELECT * FROM `community`;
+----+-------+
| id | name  |
+----+-------+
|  1 | Lorem |
|  2 | Ipsum |
|  3 | Sit   |
|  4 | Dolor |
+----+-------+

SELECT * FROM `community_member`;
+----+------+-----------+
| id | user | community |
+----+------+-----------+
|  1 |    1 |         1 |
|  2 |    2 |         3 |
|  3 |    1 |         4 |
|  1 |    2 |         4 |
|  2 |    1 |         3 |
+----+------+-----------+
```

Dengan data di atas, terlihat 4 komunitas, sementara user login yang memiliki id `1` tergabung dengan komunitas id 1, 3, dan 4. Formatter ini bertugas mengisi property `status` pada object community jika di format dengan config di atas.

```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Community_model', 'Community');

        $comms = $this->Community->getBy('id', [1,2,3], true);
        $comms = $this->formatter->community($comms, false, true);

        deb($comms);
    }
}
```

Dengan script di atas, fungsi `deb` akan menghasilkan data yang kurang lebih seperti di bawah:
```
Array
(
    [0] => stdClass Object
        (
            [id] => 3
            [name] => Sit
            [status] => stdClass Object
                (
                    [id] => 2
                    [user] => 1
                    [community] => 3
                )

        )

    [1] => stdClass Object
        (
            [id] => 2
            [name] => Ipsum
        )

    [2] => stdClass Object
        (
            [id] => 1
            [name] => Lorem
            [status] => stdClass Object
                (
                    [id] => 1
                    [user] => 1
                    [community] => 1
                )

        )

)
```

Lihat bahwa sekarang property `status ` berisi baris dari tabel `community_member`.

## @parent[table]
```
PARAMETER
    table String Tabel dimana details object disimpan.
```

```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'user' => '@parent[user]'
    )
);
```
Formatter untuk mengambil detials dari tabel lain berdasarkan table id dan object property.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->user = 1;

        // sekarang format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->user->fullname;
    }
}
```
Lihat contoh di atas, nilai property `user` yang sebelumnya adalah `1` ( yang adalah id user ), begitu diformat menjadi object yang berisi data yang diambil dari table `user`.

## @partial[table]
```
PARAMETER
    table String Tabel dimana data lebih lengkap tentang suatu property disimpan.
```
```PHP
$config['object_formatter'] = array(
    'user' => array(
        'social' => '@partial[user_social]'
    )
);
```

Formatter yang bertugas mencari data lebih lengkap tentang object yang sedang aktif dengan key nama object itu sendiri. Contohnya, kita sudah punya tabel `user`, kita bisa saja menambahkan property social seperti `facebook`, `twitter`, dll pada tabel ini. Tapi mengingat property-property ini jarang digunakan, alangkah baiknya mereka disimpan di tabel lain. Kita bisa menyimpannya di tabel `user_social`. Dan dengan formatter seperti di atas, formatter akan mencari data lebih lengkap tentang user sosial di tabel `user_social` dengan key `user`.

Ini adalah tabel yang saya punya sekarang:
```
mysql> DESC `user`;
+----------+--------------+------+-----+-------------------+----------------+
| Field    | Type         | Null | Key | Default           | Extra          |
+----------+--------------+------+-----+-------------------+----------------+
| id       | bigint(20)   | NO   | PRI | NULL              | auto_increment |
| name     | varchar(25)  | NO   | UNI | NULL              |                |
| created  | timestamp    | NO   |     | CURRENT_TIMESTAMP |                |
+----------+--------------+------+-----+-------------------+----------------+

mysql> DESC `user_social`;
+----------+--------------+------+-----+---------+----------------+
| Field    | Type         | Null | Key | Default | Extra          |
+----------+--------------+------+-----+---------+----------------+
| id       | int(11)      | NO   | PRI | NULL    | auto_increment |
| facebook | varchar(100) | YES  |     | NULL    |                |
| twitter  | varchar(100) | YES  |     | NULL    |                |
| user     | int(11)      | YES  |     | NULL    |                |
+----------+--------------+------+-----+---------+----------------+
```

Dengan config di atas, formatter akan mencari data property `social` di tabel `user_social` dimana kolom `user` adalah `id` dari object yang sedang aktif.

```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $this->load->library('ObjectFormatter', '', 'formatter');
        $user = $this->formatter->user($this->user, false, true);
        deb($user);
    }
}
```

Fungsi di atas akan menghasilkan:
```
stdClass Object
(
    [id] => 1
    [name] => root
    ...
    [social] => stdClass Object
        (
            [id] => 1
            [facebook] => http://facebook.com/
            [twitter] => http://twitter.com/
            [user] => 1
        )

)
```

Lihat sekarang object user memiliki property `social` yang mana datanya diambil dari tabel `user_social`.

## string
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'view' => 'string'
    )
);
```
Mengkonversi nilai property menjadi string. Ini adalah alternative untuk `$object->property = (string)$object->property`.

## text
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'content' => 'text'
    )
);
```
Mengubah nilai property menjadi object text ( `objText` ). Nilai property ini nantinya menjadi suatu object yang jika di-`echo` akan menghasilkan string sesuai dengan data sebelumnya. Tapi memiliki property-property tambahan yang memudahkan proses di template:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        $this->load->library('ObjectFormatter', '', 'formatter');

        $object = new stdClass;
        $object->content = "Lorem ipsum' dolor sit <strong>amet</strong>, consectetur adipiscing elit";

        // sekarang format object dengan nilai config sebelumnya
        $object = $this->formatter->my_post($object);
        
        echo $object->content;
        // Lorem ipsum' dolor sit <strong>amet</strong>, consectetur adipiscing elit

        // Mengambil semua text setelah dibersihkan dari syntax html
        echo $object->content->clean();
        // Lorem ipsum&#039; dolor sit amet , consectetur adipiscing elit

        // Mengambil 30 karakter pertama setelah di-htmlspecialchars
        // dan semua tag HTML dihilangkan
        echo $object->content->chars(30);
        // Lorem ipsum&#039; dolor sit am

        // Mengambil 6 kata pertama setelah di-htmlspecialchars
        // dan semua tag HTML dihilangkan, sebagai catatan kalau kata adalah
        // semua karakter yang dipisahkan oleh spasi.
        echo $object->content->words(6);
        // Lorem ipsum&#039; dolor sit amet ,

        // Mengambil semua text setelah di-htmlspecialchars-kan
        echo $object->content->safe();
        // Lorem ipsum&#039; dolor sit &lt;strong&gt;amet&lt;/strong&gt;, consectetur adipiscing elit
    }
}
```