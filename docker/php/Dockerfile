# Start with PHP 8.3 FPM (FastCGI Process Manager)
FROM php:8.3-fpm

# Update package list and install dependencies
# For Composer and version control
# For downloading stuff
# Required for GD extension (images)
# Required for mbstring
# Required for XML handling
# Required for Zip handling
# Required for intl extension
# For Composer
# Also for Composer

RUN apt-get update && apt-get install -y \
    git \                   
    curl \                  
    libpng-dev \            
    libonig-dev \           
    libxml2-dev \           
    libzip-dev \            
    libicu-dev \            
    zip \                   
    unzip                   

# Clean up to reduce image size
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
# Each one serves specific purpose:
# Database connections
# Better string handling
# Image metadata
# Process control
# Better math functions
# Image manipulation
# Internationalization
# ZIP archives
# Code caching for performance

RUN docker-php-ext-install \
    pdo_mysql \           
    mbstring \            
    exif \                
    pcntl \               
    bcmath \              
    gd \                  
    intl \                
    zip \                 
    opcache               

# Redis for caching/sessions
RUN pecl install redis && docker-php-ext-enable redis

# Xdebug for debugging - REMOVE IN PRODUCTION!
RUN pecl install xdebug && docker-php-ext-enable xdebug

# Get Composer (PHP package manager)
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Add our PHP config
COPY ./docker/php/php.ini /usr/local/etc/php/conf.d/custom.ini

# Set working directory
WORKDIR /var/www

# What command to run
CMD ["php-fpm"]

# Document that we use port 9000
EXPOSE 9000
