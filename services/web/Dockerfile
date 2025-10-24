ARG APACHE_VERSION=''
FROM httpd:${APACHE_VERSION:+${APACHE_VERSION}-}alpine

ENV TZ=Asia/Tokyo

RUN apk add tzdata

# conf
COPY ./services/web/000-default.conf /usr/local/apache2/conf/extra/
RUN echo 'Include conf/extra/000-default.conf' >> /usr/local/apache2/conf/httpd.conf

WORKDIR /var/www
