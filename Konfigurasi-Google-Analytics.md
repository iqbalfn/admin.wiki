Engine ini sudah terintegrasi dengan google analytics. Dari menu `/admin/stat/realtime` menujukkan data yang hampir sama dengan halaman dasbor Google Analytics.

[[images/Konfigurasi-Google-Analytics-Figure-1.png|alt=google analytics statistic]]

Lanjutkan konfigurasi hanya jika project ini ingin dihubungkan dengan google analytics. Untuk bisa menampilkan data-data user statistic, engine CI Admin perlu akses ke google analytics project.

## Parameter code_google_analytics_view
Masuk ke halaman admin, dan klik `Setting > Site Params`, cari `code_google_analytics_view` dan klik `Edit` yang ada tepat di sebelah kanannya. Isikan nilainya dengan google analytics view. Untuk mendapatkan google analytics view, silahkan baca step-stepnya [disini](Google-Analytics-View).

## Parameter google_analytics_statistic
Buatkan service account untuk mewakili akses ke google analytics, ikuti step [disini](Google-Analytics-Service-Account) untuk proses pembuatannya. Begitu service account dibuat, dan kita sudah mendownload access file dalam format `json`, simpan file ini di folder `protected` di root folder project. Kembali ke `Setting > Site Params` dari halaman admin project, dan ubah nilai parameter `google_analytics_statistic` menjadi nama file yang baru saja kita download. Contoh nama file dan nilai parameter `google_analytics_statistic` adalah `CI Admin-e5f33eb4d8bc.json`.

## Parameter google_analytics_content_group
Engine CI Admin khusus untuk module `post` sudah mendukung konten grouping di level google analytics. Untuk menentukan group yang akan digunakan untuk suatu post, di sidebar editor post sudah ada input text dengan nama `GAnalytics Group`

[[images/Google-Analytics-Content-Grouping-Figure-1.png|alt=google analytics content grouping]]

Agar google analytics tahu kalau salah satu post di engine CI Admin mungkin punya konten grouping, sebelumnya kita harus mengatur konten grouping di google analytics. Ikuti step pembuatan (konten grouping di google analytics)[Google-Analytics-Content-Group], begitu selesai, update nilai `google_analytics_content_group` di site parameters dengan nilai index yang digunakan pada saat pembuatan konten grouping.