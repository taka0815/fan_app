FROM php:8.2-fpm

# システム依存パッケージとPHP拡張をインストール
RUN apt-get update && apt-get install -y \
    git curl libpng-dev libjpeg-dev libfreetype6-dev zip unzip \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd pdo pdo_mysql \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Composer をインストール
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Laravel の vendor キャッシュ用
COPY composer.json composer.lock ./
RUN composer install --no-scripts --no-autoloader || true
