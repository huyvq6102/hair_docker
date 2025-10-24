ARG PHP_VERSION=''
FROM php:${PHP_VERSION:+${PHP_VERSION}-}fpm

ENV TZ=Asia/Tokyo \
    LANG=ja_JP.UTF-8 \
    LANGUAGE=ja_JP:ja \
    LC_ALL=ja_JP.UTF-8 \
    COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_HOME=/composer

RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y \
    #
    ### ロケール関係
    libicu-dev \
    locales \
    && locale-gen ja_JP.UTF-8 \
    && localedef -f UTF-8 -i ja_JP ja_JP.UTF-8 \
    #
    ### パッケージ
    && apt-get install -y \
    git \
    libfreetype6-dev \
    libjpeg-dev \
    libjpeg62-turbo-dev \
    libonig-dev \
    libpng-dev \
    libxml2-dev \
    libzip-dev \
    nodejs \
    npm \
    unzip \
    zip \
    #
    ### 拡張パッケージ
    && docker-php-ext-install \
    ctype \
    dom \
    fileinfo \
    intl \
    mbstring \
    mysqli \
    opcache \
    pdo \
    pdo_mysql \
    xml \
    zip \
    #
    ### GD
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd \
    #
    ### Xdebug
    && pecl install \
    xdebug \
    && docker-php-ext-enable \
    xdebug \
    #
    ### nodejs、npm
    && npm install -g n \
    && n stable \
    && apt purge -y nodejs npm \
    #
    ### クリーン
    && apt-get autoremove -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists /var/cache/apt/archives \
    #
    ### PHPログディレクトリー
    && mkdir -p /var/log/php \
    && chmod o+w /var/log/php

### php.ini
RUN mv "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini"

### composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www
