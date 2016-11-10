## Daftar Isi

1. [Menggunakan Library](#menggunakan-library)
1. [Konfigurasi](Library-ObjectMeta-Config)

Adalah library yang bertugas mengisi konten standar halaman depan. Library ini yang bertanggungjawab mengisi membuatkan tag `meta` untuk berbagai infromasi halaman, tag `link` yang berisi informasi logo atau canonical, amphtml, membuat script google analytics berdasarkan [site parameters](Library-SiteParams), dan beberapa konten standar lainnya. Contoh di bawah adalah penggunaan sederhana dari library ini.
```PHP
// Controller
// ...
    private function _schemaPage($page){
        $schemas = array();
        // Isikan infromasi schema
        // ...
        return $schemas;
    }

    public function index(){
        // ...
        // format object `page`.
        $page = $this->formatter->page($page, false, false);
        
        // Isi nilai object meta dari method `_schemaPage`
        $page->schema = $this->_schemaPage($page);
    }
```

Kemudian pada view, panggil object `ometa` pada object `page`.
```html+php
<!DOCTYPE html>
<html>
<head>
    <?= $this->ometa->page($page); ?>
</head>
<body>
    <!-- ... -->
    <?= $this->ometa->footer(); ?>
</body>
</html>
```

Bentuk view diatas akan menghasilkan HTML seperti berikut:
```HTML
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <meta content="IE=edge,chrome=1" http-equiv="X-UA-Compatible">
    <meta name="viewport" content="width=device-width, minimum-scale=1, maximum-scale=1, user-scalable=no">
    <meta name="generator" content="AdminCI">
    <meta property="fb:app_id" content="fdsasdf">
    <meta property="fb:pages" content="asdfadsfad">
    <meta property="og:site_name" content="Admin">
    <meta name="description" content="The lorem ipsum sit dolor which is amet">
    <meta name="keywords" content="page, lorem, ipsum">
    <meta property="og:description" content="The lorem ipsum sit dolor which is amet">
    <meta property="og:image" content="http://admin.web/theme/default/static/image/logo/logo.png">
    <meta property="og:title" content="About US">
    <meta property="og:type" content="website">
    <meta property="og:url" content="http://admin.web/page/about-us">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:description" content="The lorem ipsum sit dolor which is amet">
    <meta name="twitter:image:src" content="http://admin.web/theme/default/static/image/logo/logo.png">
    <meta name="twitter:title" content="About US">
    <meta name="twitter:url" content="http://admin.web/page/about-us">
    <link href="http://admin.web/theme/default/static/image/logo/shortcut-icon.png" rel="shortcut icon">
    <link href="http://admin.web/theme/default/static/image/logo/apple-touch-icon.png" rel="apple-touch-icon">
    <link href="http://admin.web/theme/default/static/image/logo/apple-touch-icon-72x72.png" rel="apple-touch-icon" sizes="72x72">
    <link href="http://admin.web/theme/default/static/image/logo/apple-touch-icon-114x114.png" rel="apple-touch-icon" sizes="114x114">
    <link href="http://admin.web/feed.xml" rel="alternate" title="The most awesome admin system" type="application/rss+xml">
    <link href="http://admin.web/page/about-us" rel="canonical">
    <script type="application/ld+json">{"@context":"http://schema.org","@type":"WebSite","url":"http://admin.web/","description":"The standart site description that will appear on meta tag of site front page","headline":"The most awesome admin system","publisher":{"@type":"Organization","name":"Admin"},"image":"http://admin.web/static/image/logo/logo.png","name":"Admin","potentialAction":{"@type":"SearchAction","target":"http://admin.web/search?q={search_term_string}","query-input":"required name=search_term_string"}}</script>
    <script type="application/ld+json">{"@context":"http://schema.org","@type":"AboutPage","name":"About US","description":"The lorem ipsum sit dolor which is amet","url":"http://admin.web/page/about-us","dateCreated":"2016-03-23T10:10:10+07:00"}</script>
    <script type="application/ld+json">{"@context":"http://schema.org","@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"item":{"@id":"http://admin.web/","name":"Admin"}},{"@type":"ListItem","position":2,"item":{"@id":"http://admin.web/#page","name":"Page"}}]}</script>
    <script>
        (function(i, s, o, g, r, a, m) {
            i['GoogleAnalyticsObject'] = r;
            i[r] = i[r] || function() {
                (i[r].q = i[r].q || []).push(arguments)
            }, i[r].l = 1 * new Date();
            a = s.createElement(o), m = s.getElementsByTagName(o)[0];
            a.async = 1;
            a.src = g;
            m.parentNode.insertBefore(a, m)
        })(window, document, 'script', '//www.google-analytics.com/analytics.js', 'ga');
        ga('create', 'UA-55684976-2', 'auto');
        ga('send', 'pageview');
    </script>
    <title>About US - Admin</title>
</head>

<body>
    <script>
        (function(d, s, id) {
            var js, fjs = d.getElementsByTagName(s)[0];
            if (d.getElementById(id)) return;
            js = d.createElement(s);
            js.id = id;
            js.src = "//connect.facebook.net/en_US/sdk.js#xfbml=1&version=v2.6&appId=fdsasdf";
            fjs.parentNode.insertBefore(js, fjs);
        }(document, 'script', 'facebook-jssdk'));
    </script>
</body>

</html>
```
Lihat bahwa struktur view yang sesimpel itu sekarang menjadi struktur HTML dengan berbagai meta data dan tag-tag lainnya yang dibutuhkan untuk standar HTML yang rapi ( sesuai rekomendasi google dan schema.org )

## Menggunakan Library

Ada beberapa step yang perlu diikuti untuk bisa menggunakan library ini dengan benar. Untuk mempermudah pemahaman tetang hal ini, di bawah kita buatkan contoh proses pembuatan Controller yang menampilkan static page. Static page adalah halaman pada website yang kontenya static, atau hanya berubah sesekali saja. Contoh static page adalah `about us`, `contact us` ( tanpa form kirim email ), `terms of service`, `privacy policy`, `faq` dan lain sebagainya. Pada admin panel sudah ada menu `Page` di menubar yang bertugas memenej object page ( static page ).

Jika melihat file `./application/config/routes.php`, di sana sudah ada route untuk memanggil controller ini dengan bentuk `page/(:any)` yang mengarah ke `page/single/$1`. Selanjutnya kita akan membuatkan controller untuk route ini. Controller yang akan kita buat diberi nama `Page` dengan file `./application/controller/Page.php`.

Ini adalah controller awal untuk menampilkan static page:
```PHP
<?php

if(!defined('BASEPATH'))
    die;

class Page extends MY_Controller
{
    function __construct(){
        parent::__construct();
        
    }
    
    public function single($slug=null){
        if(!$slug)
            return $this->show_404();
        
        $this->load->model('Page_model', 'Page');
        $page = $this->Page->getBy('slug', $slug);
        if(!$page)
            return $this->show_404();
        
        $params = array();
        
        $this->load->library('ObjectFormatter', '', 'formatter');
        
        $page = $this->formatter->page($page, false, false);
        $params['page'] = $page;
        
        $this->respond('page/single', $params);
    }
}
```

Pada contoh di atas, controller `Page` dengan method `single` hanya mengambil data dari database, dan mengirimnya ke view dengan nama view `page/single`. Selanjutnya, kita perlu membuatkan data schema.org agar google ( search engien ) lebih paham tentang halaman ini.

Ada dua type schema yang akan kita implementasikan pada object page, pertama adalah schema [BreadcrumbList](http://schema.org/BreadcrumbList) agar google mengetahui dimana posisi halaman ini di website. Contoh di bawah adalah gambar hasil pencarian dengan target halaman memiliki schema `BreadcrumbList`.

![Search Result With BreadcrumbList](images/Library-ObjectMeta-Figure-1.png)

Perlu diketahui bahwa breadcrumblist untuk halaman `Tentang Kami` adalah `[SITENAME] > Page`, halaman yang sedang tayang tidak termasuk ke dalam breadcrumblist. Jangan masukkan object yang sedang tayang kedalam breadcrumblist. Contoh penggunakan breadcrumblist yang salah adalah `[SITENAME] > Page > Tentang Kami` untuk halaman `Tentang Kami`.

Schema kedua yang akan kita tambahkan adalah schema sesuai property `seo_schema` object halaman yang bersangkutan. Untuk saat ini, google tidak menampilkan schema ini pada hasil pencarian mereka. Tapi kita tetap perlu membuatkannya.

Jadi kedua schema ini akan dibuat di private method `_schemaPage` pada class `Page`. Method ini hanya perlu mengbalikan array yang akan di proses dan dikonversi menjadi script `application/ld+json` oleh ObjectMeta dengan fungsi [json_encode](http://php.net/json_encode). Dengan begitu, struktur method `_schemaPage` kita pada class `Page` menjadi:

```php
<?php

if(!defined('BASEPATH'))
    die;

class Page extends MY_Controller
{
    function __construct(){
        parent::__construct();
        
    }
    
    private function _schemaPage($page){
        $schemas = array();
        
        $meta_title = $page->seo_title->clean();
        if(!$meta_title)
            $meta_title = $page->title->clean();
        
        $meta_description = $page->seo_description->clean();
        if(!$meta_description)
            $meta_description = $page->content->chars(160);
        
        // Schema Sesuai Property seo_scema object page
        if($page->seo_schema->value){
            $data = array(
                '@context'      => 'http://schema.org',
                '@type'         => $page->seo_schema,
                'name'          => $meta_title,
                'description'   => $meta_description,
                'url'           => base_url($page->page),
                'dateCreated'   => $page->created->format('c')
            );
            
            $schemas[] = $data;
        }
        
        // Schema BreadcrumbList `SITE NAME > Page`.
        $breadcs = array(
            '@context'  => 'http://schema.org',
            '@type'     => 'BreadcrumbList',
            'itemListElement' => array(
                array(
                    '@type' => 'ListItem',
                    'position' => 1,
                    'item' => array(
                        '@id' => base_url(),
                        'name' => $this->setting->item('site_name')
                    )
                ),
                array(
                    '@type' => 'ListItem',
                    'position' => 2,
                    'item' => array(
                        '@id' => base_url('/#page'),
                        'name' => 'Page'
                    )
                )
            )
        );
        
        $schemas[] = $breadcs;
        
        return $schemas;
    }
    
    public function single($slug=null){
        if(!$slug)
            return $this->show_404();
        
        $this->load->model('Page_model', 'Page');
        $page = $this->Page->getBy('slug', $slug);
        if(!$page)
            return $this->show_404();
        
        $params = array();
        
        $this->load->library('ObjectFormatter', '', 'formatter');
        
        $page = $this->formatter->page($page, false, false);

        // Tambahkan schema ke object page agar di proses ObjectMeta
        // di view
        $page->schema = $this->_schemaPage($page);
        $params['page'] = $page;

        $this->respond('page/single', $params);
    }
}
```

`...`