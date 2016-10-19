Ada beberapa proses yang dilakukan di belankang layar yang akan terlalu berat jika dilakukan disetiap kali user request. Beberapa pekerjaan  yang dilakukan dibelakang layar adalah seperti mempublish scheduled post, menghitung trending berdasarkan google analytics, dan lain-lain. Untuk mendapatkan fitur lebih lengkap, engine CI Admin membutuhkan pekerjaan dibelakang layar seperti ini. Semua proses ini dilakukan oleh cronjob/crobtab dalam satuan waktu sesuau kebutuhannya masing-masing. Silahkan tambahkan cron pada system ( khusus untuk `production` env saja ) sesuai dengan kententuan dibawah:

```
No | Minute | Hour | Day | Month | Weekday | Command
---+--------+------+-----+-------+---------+--------
1. |      0 |    * |   * |     * |       * | curl HOSTNAME/admin/post/publish
2. |      0 |    2 |   * |     * |       * | curl HOSTNAME/admin/post/trending
3. |      0 | 0,12 |   * |     * |       * | curl HOSTNAME/admin/stat/calculate/alexa
4. |      0 | 0,12 |   * |     * |       * | curl HOSTNAME/admin/stat/calculate/similarweb
```
Keterangan:

1. Mempublish semua scheduled artikel yang sudah seharusnya di publikasi
2. Menghitung ulang semua trending post. Proses ini hanya bisa bekerja jika [service account google analytics](Konfigurasi-Google-Analytics#parameter-google_analytics_statistic) sudah dikonfigurasi dengan benar.
3. Menghitung ranking alexa perhari ini
4. Menghitung ranking similarweb perhari ini