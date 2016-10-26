## Daftar Isi

1. [Menggunakan Library](#menggunakan-library)
1. [Konfigurasi](#konfigurasi)

Adalah salah satu library engine CI Admin yang cukup powerful. ObjectFormatter bertugas mengisi dan memformat data dari database sehinnga siap digunakan oleh view atau API. Contoh sederhana:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');
        $post = $this->Post->get(1); // Mengambil data post dari database.
        deb($post);
    }
}
```

Pada contoh di atas, data yang diambil dari database langsung di-echo ke browser sebelum di format, sehingga hasilnya adalah:
```
stdClass Object
(
    [id] => 1
    [user] => 1
    [title] => The Title
    [slug] => the-title
    [cover] => /media/d2/73/72/d27372fbf1c49ada7fc4c64e86ee1730.JPG
    [embed] => https://www.youtube.com/watch?v=tU1krrUM26Q
    [content] => <p>The Content</p>
    [status] => 1
    [featured] => 1
    [editor_pick] => 0
    [updated] => 2016-10-24 21:14:51
    [published] => 0000-00-00 00:00:00
    [created] => 2016-10-25 04:14:51
)
```
Dengan struktur data seperti ini, view akan kesulitan untuk menyelesaikan tugasnya, karena di beberapa bagian view harus berhubungan dengan database untuk mengisi data-data tersebut. Contoh, ketika view ingin menampilkan data `fullname` user yang membuat post ini, maka view harus mengambil dari database data user dengan `id` 1. Begitu juga dengan property `created` yang harus meng-conversi nilai tanggal MySQL menjadi nilai tanggal PHP. Termasuk juga property `status`, view harus tahu arti property `status` dengan nilai 1.

Untuk menghidari proses yang berlebihan di view, maka sebaiknya data tersebut diformat sebelum dikirim ke view:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');
        $post = $this->Post->get(1); // Mengambil data post dari database.
        if($post)
            $post = $this->formatter->post($post, false, true); // format data post
        deb($post);
    }
}
```
Begitu data diformat, sekarang nilai dari variabel `$post` menjadi:
```
stdClass Object
(
    [id] => 1
    [user] => stdClass Object
        (
            [id] => 1
            [name] => root
            [fullname] => System
            [email] => root@system.admin
            [avatar] => objMedia Object
                (
                    [value] => /media/cb/14/68/cb1468a028641073925016a1cb6a4876.JPG
                    [hotlinking] => 
                )

            [about] => objText Object
                (
                    [value] => This is about me
                    [clean:objText:private] => 
                )

            [website] => http://iqbalfn.com/
            [status] => objEnum Object
                (
                    [value] => 2
                    [label] => Unverified
                )

            [created] => objDate Object
                (
                    [time] => 1477144405
                    [value] => 2016-10-22 13:53:25
                )

            [page] => /user/root
        )

    [title] => objText Object
        (
            [value] => The Title
            [clean:objText:private] => 
        )

    [slug] => the-title
    [cover] => objMedia Object
        (
            [value] => /media/d2/73/72/d27372fbf1c49ada7fc4c64e86ee1730.JPG
            [hotlinking] => 
        )

    [embed] => <iframe width="560" height="314" src="https://www.youtube.com/embed/tU1krrUM26Q" allowFullscreen="1"></iframe>
    [gallery] => 0
    [content] => objText Object
        (
            [value] => <p>The Content</p>
            [clean:objText:private] => 
        )

    [status] => objEnum Object
        (
            [value] => 1
            [label] => Draft
        )

    [featured] => 1
    [updated] => objDate Object
        (
            [time] => 1477343691
            [value] => 2016-10-24 21:14:51
        )

    [published] => objDate Object
        (
            [time] => -62169984000
            [value] => 0000-00-00 00:00:00
        )

    [created] => objDate Object
        (
            [time] => 1477368891
            [value] => 2016-10-25 04:14:51
        )

    [category] => Array
        (
            [0] => stdClass Object
                (
                    [id] => 1
                    [name] => objText Object
                        (
                            [value] => First Category
                            [clean:objText:private] => 
                        )

                    [slug] => first-category
                    [parent] => 0
                    [user] => 1
                    [description] => objText Object
                        (
                            [value] => The description
                            [clean:objText:private] => 
                        )

                    [posts] => 1
                    [updated] => objDate Object
                        (
                            [time] => 1477343690
                            [value] => 2016-10-24 21:14:50
                        )

                    [created] => objDate Object
                        (
                            [time] => 1477368798
                            [value] => 2016-10-25 04:13:18
                        )

                    [page] => /post/category/first-category
                    [chain_id] => 1
                )

        )
    [page] => /post/read/the-title
)
```
Sekarang object post juga sudah otomatis memiliki property `page` dan property `category` yang diambil dari table `post_category_chain` dengan `post_category`. Dengan data seperti di atas, view tidak lagi perlu memanggil query untuk mendapatkan data user, cukup dengan `$post->user->fullname` dan fullname user sudah bisa diprint. Begitu juga property `published`, `updated`, atau `created`, dengan perintah `$post->created->format('M d, Y H:i')` sudah langsung memformat nilai tanggal.

Data di atas diformat menggunakan config formatter seperti di bawah, data formatter disimpan di `application/config/object_formatter.php`
```PHP
$config['object_formatter'] = array(
    'post' => array(
        'category' => '@chain[post_category]',
        'title' => 'text',
        'user' => '@parent[user]',
        'page' => 'join(/post/read/|$slug)',
        'content' => 'text',
        'cover' => 'media',
        'status' => 'enum',
        'featured' => 'boolean',
        'editor_pick' => 'boolean',
        'embed' => 'embed',
        'created' => 'date',
        'published' => 'date',
        'updated' => 'date'
    )
);
```

## Menggunakan Library

Library ini tidak ter-load secara otomati, controller harus me-load secara manual sebelum digunakan. Secara umum, library ObjectFormatter diload dengan nama `formatter`.
```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
    }
```

Library ini menggunakan magic method dimana property pertama yang digunakan adalah nama object yang akan digunakan untuk memformatnya. Sebagai contoh, memanggil formatter dengan syntax `$this->formatter->post(...)` akan memformat data yang dikirim sesuai dengan formatter config dengan array key `post`. Jika config formatter dengan key `post` tidak ditemukan, maka data akan dikembalikan seperti apa adanya.

Formatter memiliki 3 parameter, yaitu:

### $objects `Array|Object`

Adalah data yang akan diformat. Bisa dalam type object untuk memformat hanya satu object, atau bisa juga dalam type array yang berisi koleksi type object untuk memformat banyak data sekaligus. Jika terdapat bayak formatter pada type object yang sama, sangat disarankan untuk melakukan formatting sekaligus.

```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');

        // memformat hanya satu object.
        $single_object = $this->Post->get(1);
        $single_object = $this->formatter->post($single_object);

        // memformat banyak object sekaligus.
        $multiple_object = $this->Post->getBy('user', 1, 12);
        $multiple_object = $this->formatter->post($multiple_object);
    }
```

### $arraykey `Boolean|String` `false`

Adalah nama property object yang akan digunakan sebagai key array pada saat pengembalian, hanya jika parameter `$objects` adalah array untuk koleksi multiple object. Jika property ini diisi dengan boolean `true` atau string `id` maka property `id` dari masing-masing object akan dijadikan array key pada saat pengembalian setelah diformat. Nilai standar untuk parameter ini adalah `false` yang artinya array key tidak dirubah.

```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');

        $multiple_object = $this->Post->getBy('user', 1, 12);

        // memformat banyak object sekaligus dimana property `slug` dijadikan array key.
        $multiple_object = $this->formatter->post($multiple_object, 'slug');
    }
```

Karena property `slug` dijadikan array key pada formatter di atas, maka nilai dari variabel `$multiple_object` sekarang menjadi:
```
Array
(
    [the-second-article] => stdClass Object
        (
            [id] => 2
            [slug] => the-second-article
            ...
        )
    [the-title] => stdClass Object
        (
            [id] => 1
            [slug] => the-title
            ...
        )
)
```

### $fetch `Boolean|Array` `true`

Parameter ketiga adalah `$fetch` yang menginformasikan data dari tabel lain yang akan diambil. Nilai standar untuk parameter ini adalah `true` yang artinya hanya mengambil data dari tabel lain yang merupakan property langsung object yang sedang diformat. Jika nilai property ini `false`, maka tidak ada data dari tabel lain yang akan diambil. Ketika formatter mengambil data dari tabel lain, maka secara internal object yang baru diambil akan diformat dengan parameter `fetch` adalah `false` kecuali ditentukan. Melihat pada contoh sebelumnya, bahwa property `user` pada object `post` memiliki config `@parent[user]`. Yang artinya data lebih lengkap tentang ini property ini ada di tabel `user`, dengan mengisi nilai parameter `$fetch` dengan `true`, maka property `user` akan diambil dari tabel `user`. Tapi jika diisi dengan `false`, maka nilai property ini tidak diambil dari tabel `user`, dan dibiarkan seperti apa adanya.

```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');

        $post = $this->Post->get(1);
        $post = $this->formatter->post($post, false, false);
    }
```

Pada contoh di atas, property `$fetch` adalah `false`, yang artinya formatter tidak akan berurusan dengan tabel lain. Dengan begitu, variabel `post` sekarang bernilai:
```
stdClass Object
(
    [id] => 1
    [user] => 1
    ...
)
```
Lihat nilai property `user` tetap berisi 1, sama seperti sebelum diformat.

Jika hanya ingin mengambil data dari tabel lain untuk properties tertentu, isikan daftar property yang akan diambil di property ini dalam format array. Contohnya, saya hanya ingin mengambil property `category`, dan `tag`, tapi tidak untuk property `user`. Dengan begitu, bentuk formatter saya menjadi:

```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');

        $post = $this->Post->get(1);

        $fetch = array(
            'category',
            'tag'
        );
        $post = $this->formatter->post($post, false, $fetch);
    }
```

Dengan bentuk formatter seperti diatas, nilai variabel `$post` sekarang adalah:
```
stdClass Object
(
    [id] => 1
    [user] => 1
    ...
    [created] => objDate Object
        (
            [time] => 1477368891
            [value] => 2016-10-25 04:14:51
        )

    [category] => Array
        (
            [0] => stdClass Object
                (
                    [id] => 1
                    [name] => objText Object
                        (
                            [value] => First Category
                            [clean:objText:private] => 
                        )

                    [slug] => first-category
                    [user] => 1
                    ...
                )

        )

    [tag] => Array
        (
            [0] => stdClass Object
                (
                    [id] => 1
                    [name] => objText Object
                        (
                            [value] => Lorem
                            [clean:objText:private] => 
                        )

                    [slug] => lorem
                    [user] => 1
                    ...
                )

        )
    ...
)
```

Lihat bahwa property `user` tetap dibiarkan seperti apa adanya, dan hanya mengisi properies `category` dan `tag`.

Kondisi yang lebih extrim lagi, bagaimana jika saya tidak perlu property `$user` dari `post`, tapi saya perlu property `category` dan property `user` dari masing-masing category tersebut? Dengan kondisi seperti ini, nilai parameter `fetch` bisa buat seperti dibawah:
```php
    public function index(){
        $this->load->library('ObjectFormatter', '', 'formatter');
        $this->load->model('Post_model', 'Post');

        $post = $this->Post->get(1);

        $fetch = array(
            'category' => array( 'user' )
        );
        $post = $this->formatter->post($post, false, $fetch);
    }
```

Dengan bentuk formatter seperti di atas, property dari `post` yang diambil dari tabel lain hanya property tabel. Karena nilai `fetch` untuk property category disini adalah `array`, maka nilai dari array ini akan diteruskan ke formatter `post_category`. Ingat, bahwa masing-masing object yang diambil dari tabel lain akan diformat juga secara internal. Dengan bentuk `fetch` seperti ini, maka nilai dari variabel `post` sekarang adalah:
```
stdClass Object
(
    [id] => 1
    [user] => 1
    ...
    [created] => objDate Object
        (
            [time] => 1477368891
            [value] => 2016-10-25 04:14:51
        )

    [category] => Array
        (
            [0] => stdClass Object
                (
                    [id] => 1
                    [name] => objText Object
                        (
                            [value] => First Category
                            [clean:objText:private] => 
                        )

                    [slug] => first-category
                    [parent] => 0
                    [user] => stdClass Object
                        (
                            [id] => 1
                            [name] => root
                            [fullname] => System
                            ...
                        )
                )
        )

    [amp] => /post/amp/the-title
    [page] => /post/read/the-title
)
```

Lihat bahwa sekarang masing-masing property `user` dari property `category` berisi informasi `user`, tapi tidak untuk property `user` dari object `post`.

Bentuk `fetch` bisa sangat panjang jika memang membutuhkan data lebih dalam. Contoh di bawah adalah bentuk `fetch` yang mungkin terjadi:
```PHP
    $fetch = array(
        'category' => array(
            'category_parent' => array(
                'user' => array( ... )
            )
        ')
    );
```

## Konfigurasi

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

1. [boolean](#)
1. [chain](#)
1. [date](#)
1. [delete](#)
1. [embed](#)
1. [enum](#)
1. [integer](#)
1. [join](#)
1. [location](#)
1. [media](#)
1. [media-list](#)
1. [member](#)
1. [parent](#)
1. [partial](#)
1. [string](#)
1. [text](#)

### boolean
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'featured' => 'boolean'
    )
);
```
Formatter yang bertugas mengubah nilai MySQL menjadi `boolean` PHP. Ada beberapa kondisi nilai property yang akan diubah menjadi false, yaitu `0, '0', 'no', 'false', false, null`. Integer 0 dan string 0 akan tetap diubah menjadi false, begitu juga teks false dan boolean false akan tetap diubah menjadi false. Selain dari nilai itu akan bernilai true.

### date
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

### delete
```PHP
$config['object_formatter'] = array(
    'user' => array(
        'password' => 'delete'
    )
);
```
Formatter untuk menghapus property dari object. Ketika ingin mengirimkan object ke view atau API, mungkin akan lebih baik jika menghapus data-data yang bersifat sensitif seperti password. Dengan formatter ini, property `password` akan dihapus dari object `user`.

### embed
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

### enum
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

### integer
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'amount' => 'integer'
    )
);
```
Mengkonversi nilai property menjadi integer. Ini adalah alternative untuk `$object->property = (int)$object->property`.

### join(options)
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

### location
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

### media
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

### media-list
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'images' => 'media-list'
    )
);
```
Sama seperti formatter `media`. Hanya saja untuk formatter ini, diharapkan isi dari property `images` adalah koleksi media-media yang dipisahkan dengan `,` koma. Isi property ini dipisahkan dengan koma dan masing-masing konten diubah menjadi object media ( `objMedia` ).

### string
```PHP
$config['object_formatter'] = array(
    'my_post' => array(
        'view' => 'string'
    )
);
```
Mengkonversi nilai property menjadi string. Ini adalah alternative untuk `$object->property = (string)$object->property`.

### text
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