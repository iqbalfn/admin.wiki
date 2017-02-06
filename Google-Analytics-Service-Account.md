Ikuti video di bawah untuk membuat service account, dan mendaftarkannya ke google analytics, serta mendownload access account file:

[![Google Analytics Service Account](images/Google-Analytics-Service-Account-Figure-1.png)](https://www.youtube.com/watch?v=STFMHnSZSFw)

Begitu access account dalam format `json` sudah didownload, simpan file tersebut di folder `protected` to root folder project, dan update nilai [site parameter](Konfigurasi-Google-Analytics#parameter-google_analytics_statistic) `google_analytics_statistic` dengan nilai nama file access account tersebut, pada contoh video di atas, nama file access account adalah `CI Admin-e5f33eb4d8bc.json`.

## Manual Step

1. Buka [Google Developer Console](https://console.developers.google.com/)
1. Di menu `Project` kiri atas, pilih project google untuk project ini. Atau pilih `Create Project` kalau belum pernah membuat project sebelumnya. Jika sudah pernah membuat project, lanjut ke step 3. Jika belum, ikuti sub-step di bawah:
   1. Pilih `Create Project` dari dropdown.
   1. Pada popup yang muncul, isikan `Project name` dengan nama project, dan klik `Create`. Tunggu beberapa saat sampai proses pembuatan project selesai. Begitu selesai, Anda akan dialihkan ke halaman single project baru yang kita buat.
1. Klik `Credentials` di navigasi kiri.
1. Pada tab `Credentials` yang muncul, pilih `Create credentials`, dan pilih `Service account key` pada dropup yang muncul.
1. Pada dropdown `Service account`, pilih `Compute Engine default service account`, dan pada `Key type` pilih `JSON`. Klik `Create`.
1. File access account pun otomatis terdownload. Simpan file tersebut untuk nanti dimasukan ke folder `protected` di root folder project.
1. Kembali ke halaman depan project di halaman google developer console. Di menu navigasi, klik `Credentials`
1. Disebelah kanan `Service account keys`, klik `Manage service accounts`
1. Pada halaman baru yang muncul, cari `Service Account ID` yang `Key ID`-nya bukan `No keys`. Pilih `Service Account ID` yang `Key ID` nya beruba hash MD5. Select, dan salin `Service Account ID` tersebut.
1. Buka halaman admin google analytics, dan tambahkan `Service Account ID` yang disalin sebelumnya menjadi salah satu user didalamnya, berikan akses `Read & Analize`. Lihat video untuk lebih jelasnya.
1. Kembali ke halaman depan project google developer console.
1. Klik `Library` di navigasi kiri.
1. Pada tag `Google APIs`, pada kolom pencarian, ketik `Analytics API`. Klik `Google Analytics Reporting API`, pada halaman baru yang terbuka, klik `Enable`.
1. Kembali lagi kehalaman sebelumnya, dan ketik lagi `Analytics API`. Klik `Analytics API` dan pada halaman baru yang terbuka, klik `Enable`.