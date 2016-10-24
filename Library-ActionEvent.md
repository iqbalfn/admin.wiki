Adalah library yang menangani event-listener. Sangat disarankan untuk memanggil suatu event disetiap kejadian yang ada di controller. Library ini didefinisikan di `application/libraries/ActionEvent.php`, dan ter-load secara otomatis di semua controller yang extends dari `MY_Controller`.

Contoh di bawah menunjukkan cara untuk memanggil suatu event dari controller:
```PHP
class Object extends MY_Controller
{
    function __construct(){
        parent::__construct();
    }

    public function remove($id=null){
        $this->load->model('Post_model', 'Post');

        $post = $this->Post->get($id);
        if(!$post)
            return $this->show_404();

        // Hapus baris dari database.
        $this->Post->remove($id);

        // Panggil event post terhapus
        $this->event->post->deleted($post);
    }
}
```

Object `$this->event` adalah class dengan magic method `__call` dimana property pertama adalah nama object atau nama tabel, pada contoh di atas, property pertama yang digunakan adalah `post` dari `$this->event->post` yang berarti event diberikan kepada object post. Kemudian dilanjutkan dengan nama event yang terjadi yaitu `deleted` dengan parameter pertama adalah object yang dihapus.

## File Events

Semua file envets disimpan di folder `application/events/*.php` dimana nama file yang ada di dalam folder tersebut adalah nama object yang mewakilinya. Contohnya, untuk object `post` akan disimpan di `application/eventes/post.php`

Di dalam file event tersebut diharapkan terdapat fungsi-fungsi yang akan dipanggil ketika suatu event terjadi. Namai fungsi event dengan `event_[object]_[event_name]`. Dengan begitu, fungsi yang akan dipanggil ketika post dibuat dengan memanggil `$this->event->post->updated($old_post, $new_post)` adalah fungsi `event_post_updated`.

## Methods

Method dari object yang dikenal adalah:

### created($object)
```
PARAMETER
    $object Object object yang baru di insert keDB.
```

Dipanggil ketika baru saja menambahkan data ke tabel.
```PHP
    public function create(){
        // ...
        $object = // ...;
        $object['id'] = $this->Post->create($object);

        // Panggil event created
        $this->event->post->created($object);
    }
```

### deleted($object)
```
PARAMETER
    $object Object object yang baru dihapus dari DB.
```

Dipanggil ketika baru saja menghapus data dari tabel.
```PHP
    public function remove($id){
        // ...
        $object = // ...;

        // Panggil event deleted
        $this->event->post->deleted($object);
    }
```

### updated($old_object, $new_object)
```
PARAMETER
    $old_object Object object dengan data lama.
    $new_object Object object dengan data terbaru.
```

Dipanggil ketika baru saja mengubah data object di tabel.
```PHP
    public function edit($id){
        // ...
        $old_object = // ...;
        $new_object = // ...;
        
        // Panggil event updated
        $this->event->post->updated($old_object, $new_object);
    }
```