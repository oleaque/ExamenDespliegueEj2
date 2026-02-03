FROM php:8.2-apache


RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli


COPY index.php /var/www/html/pinacoteca



# Expone el puerto 80
EXPOSE 80
