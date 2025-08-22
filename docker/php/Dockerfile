# PHP 8.3のFPMイメージをベースとして使用
FROM php:8.3-fpm-alpine

# システムパッケージとPHP拡張機能をインストール
RUN apk update && apk add --no-cache \
    git \
    bash \
    mysql-client \
    oniguruma-dev \
    libxml2-dev \
    build-base \
    php83-dev \
    # ICUライブラリをインストール
    icu-dev \
    # PHP拡張機能のインストール
    && docker-php-ext-install \
    pdo_mysql \
    mbstring \
    xml \
    intl \
    # PECL拡張機能のインストール
    && pecl install -o -f redis \
    && rm -rf /tmp/pear \
    && docker-php-ext-enable redis

# Composerをインストール
COPY composer.phar /usr/local/bin/composer

# 作業ディレクトリを /var/www/html に設定
WORKDIR /var/www/html

# 権限を設定
RUN chown -R www-data:www-data /var/www/html

# ポート9000を公開
EXPOSE 9000