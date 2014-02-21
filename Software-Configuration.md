#### Elasticsearch
 - type: `binary`
 - location: `/usr/local/elasticsearch`
 - config: `/usr/local/elasticsearch/config/elasticsearch.yml`

#### MySQL: MariaDB + TokuDB
 - type: `binary`
 - location: `/usr/local/mysql`
 - config: `/etc/my.conf`

#### MongoDB: TokuMX
 - type: `binary`
 - location: `/usr/local/mongodb`
 - config: `/etc/mongodb.conf`

#### Nginx
 - type: `source`
 - configure: `--with-debug --with-ipv6 --with-http_realip_module --with-http_ssl_module --with-http_spdy_module --with-http_gzip_static_module --add-module=ngx_cache_purge`
 - location: `~`
 - config: `/usr/local/nginx/conf/nginx.conf`

#### NodeJS
 - type: `source`
 - location: `~`

#### OpenJDK
 - type: `apt`
 - configure: `none`
 - location: `~`

#### PHP
 - type: `source`
 - configure: `--enable-fpm --enable-zip --enable-sockets --with-pdo-mysql --with-mysqli --with-mysql --with-gettext --with-gd --enable-ftp --enable-exif --with-curl --with-bz2 --with-openssl --with-mcrypt --enable-mbstring --with-jpeg-dir --with-png-dir --with-zlib --enable-bcmath --enable-intl`
 - location: `~`
 - config: `/usr/local/lib/php.ini`, `/usr/local/etc/php-fpm.conf`

#### Redis
 - type: `source`
 - configure: `none`
 - location: `~`
 - config: `/etc/redis.conf`

#### Sphinx Search
 - type: `source`
 - configure: `--enable-id64`
 - location: `~`
 - config: `/usr/local/etc/sphinx.conf`
 