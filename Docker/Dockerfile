# Use official WordPress image as base
FROM wordpress:latest

# Install PHP extensions if needed
RUN docker-php-ext-install mysqli


COPY ./wp-content /var/www/html/wp-content
