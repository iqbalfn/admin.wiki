Engine ini sudah terintegrasi dengan google analytics. Dari menu `/admin/stat/realtime` menujukkan data yang hampir sama dengan halaman dasbor Google Analytics.

[[images/Konfigurasi-Google-Analytics-Figure-1.png|alt=google analytics statistic]]

Lanjutkan konfigurasi hanya jika project ini ingin dihubungkan dengan google analytics. Untuk bisa menampilkan data-data user statistic, engine CI Admin perlu akses ke google analytics project.

## Parameter code_google_analytics_view

Masuk ke halaman admin, dan klik `Setting > Site Params`, cari `code_google_analytics_view` dan klik `Edit` yang ada tepat di sebelah kanannya. Isikan nilainya dengan google analytics view. Untuk mendapatkan google analytics view, silahkan baca step-stepnya [disini](Google-Analytics-View).

## Parameter google_analytics_statistic

Buatkan service account untuk mewakili akses ke google analytics, ikuti step [disini](Google-Analytics-Service-Account) untuk proses pembuatannya. Begitu service account dibuat, dan kita sudah mendownload access file dalam format `json`, simpan file ini di folder `protected` di root folder project. Kembali ke `Setting > Site Params` dari halaman admin project, dan ubah nilai parameter `google_analytics_statistic` menjadi nama file yang baru saja kita download. Contoh nama file dan nilai parameter `google_analytics_statistic` adalah `ci-admin-9bb83354b929.json`.