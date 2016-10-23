Mengingat semua controller harus extends dari `MY_Controller`, maka secara otomatis controller bisa menggunakan methods dan properties di bawah:

1. [ajax](#ajaxdata-errorfalse-appendnull)
1. [can_i](#can_iperms)
1. [event](#event)
1. [enum](#enum)
1. [form](#form)
1. [menu](#menu)
1. [ometa](#ometa)
1. [redirect](#redirectnext-statusnull)
1. [respond](#respondview-paramsarray)
1. [session](#session)
1. [setting](#setting)
1. [show_404](#show_404)
1. [theme](#theme)
1. [user](#user)

## session
Adalah property dari controller yang menyimpan informasi session user yang sedang login dalam type object.
```PHP
<?php

class Object extends MY_Controller
{
    function __construct(){
        $session = $this->session;
        deb($session);
    }
}
```
Contoh diatas akan menhasilkan `null` jika tidak ada user yang sedang login, atau seperti di bawah jika sudah ada user yang sudah login:
```
stdClass Object
(
    [id] => 1
    [user] => 1
    [hash] => $2y$10$X0F3BNgAiDq75Enbl9x/guRixEGZLs3PmX0ybVjOpGeJ9fm.3XJoi
    [created] => 2016-10-23 18:51:44
)
```

## user
Adalah property dari controller yang menyimpan informasi user yang sedang login dalam type object.
```PHP
<?php

class Object extends MY_Controller
{
    function __construct(){
        $user = $this->user;
        deb($user);
    }
}
```
Contoh diatas akan menhasilkan `null` jika tidak ada user yang sedang login, atau seperti di bawah jika sudah ada user yang sudah login:
```
stdClass Object
(
    [id] => 1
    [name] => root
    [fullname] => System
    [password] => $2y$10$Fyny0EXBwGlzPYrr/wSOL.ScgC0B6Irgyttuc/w9kkMwaAd2Vk/l6
    [email] => root@system.admin
    [avatar] => /media/cb/14/68/cb1468a028641073925016a1cb6a4876.JPG
    [about] => This is about me
    [website] => http://iqbalfn.com/
    [status] => 2
    [created] => 2016-10-22 13:53:25
    [perms] => Array
        (
            [0] => update-user_session
            [1] => update-user_permission
            ...
        )
)
```

## enum
Adalah object yang menangani semua nilai enum yang ada di system. Semua data enum di ambil dari tabel `site_enum` atau cache dengan nama `site_enum` jika ada. Object property `enum` dibuat dari library `application/libraries/SiteEnum.php` dan secara otomatis ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang enum ada di [SiteEnum](Library-SiteEnum).

## setting
Adalah object yang menangani semua data setting yang ada di system. Semua data setting diambil dari tabel `site_params` atau dari cache dengan nama `site_params` jika ada. Object `setting` dibuat dari library `application/libraries/SiteParams.php` dan secara otomatis ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang setting ada di [SiteParams](Library-SiteParams).

## theme
Adalah object yang menangani semua data theme yang ada di system. Data theme yang akan digunakan adalah theme dari data setting dengan nama `site_theme` atau jika URI diawali dengan `/admin`, maka theme yang digunakan adalah `admin`. Object `theme` dibuat dari library `application/libraries/SiteTheme.php` dan secara otomatis ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang setting ada di [SiteTheme](Library-SiteTheme).

## menu
Adalah object yang menangani semua menu yang ada di situs dan di halaman admin. Data menu diambil dari tabel `site_menu` untuk halaman depan situs, atau dari file `application/libraries/SiteMenu.php` khusus untuk admin. Object menu dibuat dari library `application/libraries/SiteMenu.php` dan secara langsung ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang menu ada di [SiteMenu](Library-SiteMenu).

## form
Adalah object yang mengangi semua aktifitas form di site dan admin. Data form validation diambil dari `application/config/form_validation.php`. Object form dibuat dari library `application/libraries/SiteForm.php` dan secara langsung ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang form ada di [SiteForm](Library-SiteForm).

## ometa
Adalah object yang mengisi data meta pada `head` halaman depan site. Data meta diambil dari file `application/config/object_meta.php`. Object ometa dibuat dari lirary `application/libraries/ObjectMeta.php` dan langsung ter-load pada semua controller yang extends dari `MY_Controller`. Lebih lengkap tentang ometa ada di [ObjectMeta](Library-ObjectMeta).

## event
Adalah object yang menangani event-listener pada setiap aktifitas di engine. Data event-listener diambil dari `application/events/*.php` berdasarkan nama object yang mengalami event. Object event dibuat dari library `application/libraries/ActionEvent.php` dan langsung ter-load pada semua controller jika extends dari `MY_Controller`. Lebih lengkap tentang event ada di [ActionEvent](Library-ActionEvent).

## ajax($data, $error=false, $append=null)
```
PARAMETER
    $data Mixed data yang dikirim ke browser
    $error Boolean indikasi kalau respond berupa error
    $append Array Tambahan data yang akan dikirim ke browser.
```

Adalah method yang bertugas membentuk respond ke dalam format JSON, dan mengembalikannya ke-user dengan content-type `application/json`, atau `application/javascript` jika user memanggil dengan parameter `cb` atau `callback` ( JSONP ).
```PHP
<?php

class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function index(){
        $data = array(
            'title' => 'The title',
            'content' => 'This is the content'
        );

        // respond as ajax
        $this->ajax($data);
    }
}
```
Contoh di atas akan mengembalikan data seperti di bawah ke client:
```json
{
    "data": {
        "title": "The title",
        "content": "This is the content"
    },
    "error": false
}
```
Jika dalam suatu kondisi perlu mengambalikan data error, maka isikan parameter kedua dengan nilai error.
```PHP
    public function index(){
        $this->ajax(null, 'No user found');
    }
```
Script di atas akan mengembalikan data seperti di bawah ke browser:
```json
{
    "data": null,
    "error": "No user found"
}
```

Jika memerlukan tambahan data diluar dari key `data`, tambahkan data tersebut di parameter ketiga.
```PHP
    public function index(){
        $data = array(
            'name' => 'The name',
            'description' => 'The description'
        );
        $additional_data = array(
            'page' => 1,
            'next' => '?page=2'
        );
        $this->ajax($data, false, $additional_data);
    }
```
Script di atas akan mengembalikan data seperti di bawah ke browser:
```json
{
    "data": {
        "name": "The name",
        "description": "The description"
    },
    "error": false,
    "page": 1,
    "next": "?page=2"
}
```

## can_i($perms)
```
PARAMETER
    $perms String nama permission yang ingin dicek
RETURN
    Boolean true jika user yang sedang login memiliki permission `$perms`, atau false jika tidak.
```

Method yang bertugas menge-cek jika user yang sedang login memiliki suatu permission atau tidak. Banyak digunakan pada panel admin untuk memastikan user yang mengakses benar-benar memiliki hak untuk melakukan suatu tindakan. Data permission diambil dari tabel `user_perms`.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function index(){
        $perm = $this->can_i('update-post');
        deb($perm);
    }
}
```
Nilai `$perm` di atas bernilai `true` jika user yang sedang login memiliki permission `update-post`, dan bernilai `false` jika tidak.

## redirect($next='/', $status=null)
```
PARAMETER
    $next String URI kemana user akan diredirect.
    $status Integer HTTP status untuk proses redirection.
```

Method yang bertugas me-redirect user ke suatu alamat tertentu. Jika parameter `$next` diawali dengan `http(s)`, maka redirector akan mengarahkan user ke alamat tersebut, jika tidak, maka akan ditambahkan host aplikasi yang sedang berjalan.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function index(){
        // logic
        // ...
        $this->redirect('/'); // Redirect user ke http://[sitehost].[ext]/
    }
}
```

## respond($view, $params=array())
```
PARAMETER
    $view String nama view dari template yang akan digunakan.
    $params Array name-value pair data yang akan dikirim ke view.
```

Menggenerasi template berdasarkan template yang sedang aktif dengen mengirimkan data `params` berupa variabel dari key array ke view. Selalu gunakan method ini untuk memanggil view.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function index(){
        // logic
        // ...
        $params = array(
            'title' => 'Homepage',
            'posts' => array(...)
        );
        $this->respond('home', $params); // Generasi template theme/default/home.php
    }
}
```

## show_404()
Adalah method untuk menampilkan halaman 404. Fungsi ini akan mengecek data redirect dari `url_redirection`, jika data tidak ada, maka akan menggenerasi dan menampilkan template dari `theme/[nama theme aktif]/404.php`.
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function index($slug=null){
        // ...
        $this->load->model('Post_model', 'Post');
        $post = $this->Post->getBy('slug', $slug, 1);

        if(!$post)
            return $this->show_404();
        // ...
    }
}
```