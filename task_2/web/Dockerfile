FROM php:7.3-fpm

RUN apt-get update && apt-get install -y \
    nginx \
    supervisor \
    procps \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /run/php \
    && chown www-data:www-data /run/php

RUN rm -f /etc/nginx/sites-enabled/default \
          /etc/nginx/sites-available/default || true

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

COPY www.conf /usr/local/etc/php-fpm.d/www.conf

RUN rm -f /usr/local/etc/php-fpm.d/zz-docker.conf \
          /usr/local/etc/php-fpm.d/docker.conf || true

CMD ["/usr/bin/supervisord", "-n"]
