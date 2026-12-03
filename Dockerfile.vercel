FROM php:8.2-apache

RUN apt-get update \
    && apt-get install -y --no-install-recommends libpq-dev libzip-dev libxml2-dev \
    && docker-php-ext-install -j"$(nproc)" dom \
    && docker-php-ext-install -j"$(nproc)" xml simplexml xmlreader xmlwriter zip pdo_pgsql \
    && rm -rf /var/lib/apt/lists/*

RUN sed -ri 's!/var/www/html!/var/www/html/public!g' /etc/apache2/sites-available/*.conf /etc/apache2/apache2.conf \
    && a2enmod headers \
    && printf '%s\n' \
        'memory_limit=512M' \
        'upload_max_filesize=50M' \
        'post_max_size=52M' \
        'max_execution_time=300' \
        > /usr/local/etc/php/conf.d/saw.ini

ENV APP_STORAGE_DIR=/tmp/saw-app \
    APP_READ_ONLY=true \
    APP_REQUIRE_POSTGRES=true

WORKDIR /var/www/html
COPY . /var/www/html

EXPOSE 80
