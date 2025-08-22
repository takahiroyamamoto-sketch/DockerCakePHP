# PHP 8.3のFPMイメージをベースとして使用
FROM php:8.3-fpm-alpine

# Alpine Linuxのミラーを変更（ネットワーク問題の回避）
RUN sed -i 's/dl-cdn.alpinelinux.org/mirrors.alpinelinux.org/g' /etc/apk/repositories

# システムパッケージとPHP拡張機能をインストール
RUN apk update && apk add --no-cache \
    git \
    bash \
    mysql-client \
    oniguruma-dev \
    libxml2-dev \
    build-base \
    autoconf \
    # ICUライブラリをインストール
    icu-dev \
    # PHP拡張機能のインストール
    && docker-php-ext-install \
    pdo_mysql \
    mbstring \
    xml \
    intl \
    # PECL拡張機能のインストール
    && pecl install redis \
    && docker-php-ext-enable redis \
    # クリーンアップ
    && rm -rf /var/cache/apk/* /tmp/*

# Composerをインストール
COPY composer.phar /usr/local/bin/composer

# 作業ディレクトリを /var/www/html に設定
WORKDIR /var/www/html

# 権限を設定
RUN chown -R www-data:www-data /var/www/html

# ポート9000を公開
EXPOSE 9000