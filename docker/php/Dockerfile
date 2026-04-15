FROM php:8.3-apache

# ミドルウェアインストール
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    zip \
    unzip \
    git \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install pdo_mysql gd

# Apacheのmod_rewriteを有効化（Laravelのルーティングに必須）
RUN a2enmod rewrite

# Apacheの設定ファイルをコピー
COPY ./docker/php/000-default.conf /etc/apache2/sites-available/000-default.conf

# Composerのインストール
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html