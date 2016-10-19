Begitu proses instalasi database selesai, proses selanjutnya adalah konfigurasi di bagian PHP. Ada beberapa hal yang perlu di konfigurasi agar system berjalan lancar.

## File config.php

Buka file `application/config/config.php` dan isikan URL project di bagian `$config['base_url']` di baris `~46`. Isikan dengan format `http://NAMADOMAIN.EXT/`. Atau jika menggunakan ssl, isikan dengan `https://NAMADOMAIN.EXT/`. Jangan lupa menambahkan `/` di akhir domain.

Jika timezone yang digunakan aplikasi bukan `Asia/Jakarta` ( default ), maka ubah timezone sesuai dengan kriteria di baris ke `~501`.

## Folder application/cache/ dan media/

Folder `application/cache/` dan `media/` harus bisa ditulis dan dibaca oleh user PHP yang sedang berjalan. Coba akses halaman depan website untuk menguji folder `application/cache`. Jika folder ini bisa ditulis dan dibaca oleh user PHP, seharusnya di dalamnya langsung terisi oleh file `site_enum`, `site_menu`, dan `site_params`. Jika tidak ada, maka sepertinya user PHP belum bisa menulis ke folder ini. Untuk menguji folder `media/`, coba upload file, seperti `avatar` untuk user `root`, jika folder `media/` bisa ditulis oleh user PHP, seharusnya di dalam folder `media/` sekarang ada folder-folder yang berisi gambar avatar yang baru diupload.

## file .htaccess

Hanya jika Anda menggunakan apache, Anda mungkin ingin mengubah nilai pada file ini. Pada baris `~3` sampai `~4` bertugas untuk redirect dari situs dengan `www` ke non-`www`. Ubah teks `admin` dan `web` sesuai dengan nama domain yang digunakan.

Jika project siap di upload ke server sungguhan, pastikan juga untuk menghilangkan tanda `#` pada baris `~11` sampai dengan baris ke `~32`. Baris ini bertugas untuk meng-cache semua file static, dan meng-compress jika memungkinkan. Pastikan hanya menghilangkan tanda `#` di live server, dan tidak perlu menghilangkan di lokal selama masa proses development.

## file env

File env berisi type environment yang sedang kita gunakan. Selama proses development, biarkan isinya tetap `development`. Tujuannya agar semua error yang terjadi di source code langsung terlihat oleh developer. Begitu aplikasi siap diupload ke live server, ubah nilai fila `env` menjadi `production`, agar semua error tidak lagi muncul, user tidak perlu lihat error yang terjadi di server kita.