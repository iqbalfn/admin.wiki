## Persiapan Server

Agar engine CI Admin bisa berjalan dengan lancar, beberapa hal yang harus sudah ada di server adalah sebagai berikut:

1. ApacheHTTPD ( dengan mod_rewrite ) / Nginx
1. PHP 5.4.x atau yang lebih baru
   1. curl
   1. gd
   1. mysqli
1. MySQL 5.6.x

Engine ini disiapkan untuk berjalan di top domain, tidak disarankan menjalankannya di sub-folder seperti `domain.com/project`.

Jika menggunakan apache, ini adalah contoh `.htaccess` yang digunakan ( sudah termasuk di dalam project ):

```htaccess
RewriteEngine on

# RewriteCond %{HTTP_HOST} ^www\.admin\.web [NC]
# RewriteRule ^(.*)$ http://admin.web/$1 [L,R=301]

RedirectMatch 403 /\..*$
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . index.php

<IfModule mod_expires.c>
  ExpiresActive on

  ExpiresByType image/gif                 "access plus 9 month"
  ExpiresByType image/png                 "access plus 9 month"
  ExpiresByType image/jpg                 "access plus 9 month"
  ExpiresByType image/jpeg                "access plus 9 month"

  ExpiresByType text/css                  "access plus 2 months"
  ExpiresByType application/javascript    "access plus 2 months"
  ExpiresByType text/javascript           "access plus 2 months"

  <IfModule mod_headers.c>
    Header append Cache-Control "public"
  </IfModule>

</IfModule>

<IfModule deflate_module>
    # Enable compression for the following file types.
    AddOutputFilterByType DEFLATE application/javascript text/css text/html text/javascript text/plain text/xml
</IfModule>

<filesMatch "update\.json">
  FileETag None
  <ifModule mod_headers.c>
     Header unset ETag
     Header set Cache-Control "max-age=0, no-cache, no-store, must-revalidate"
     Header set Pragma "no-cache"
     Header set Expires "Wed, 11 Jan 1984 05:00:00 GMT"
  </ifModule>
</filesMatch>
```
Pastikan mengganti `admin.web` dengan nama domain yang digunakan.