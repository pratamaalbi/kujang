FROM php:8.2-apache

# Mengubah port default 80 menjadi dinamis mengikuti variabel PORT
RUN sed -i 's/80/${PORT}/g' /etc/apache2/sites-available/000-default.conf /etc/apache2/ports.conf

# Menyalin kode backend ke server
COPY . /var/www/html/

# Mengatur izin agar apache (www-data) bisa menulis file log
RUN chown -R www-data:www-data /var/www/html

EXPOSE 80
