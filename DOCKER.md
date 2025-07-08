# docker-compose-production.yml

```
version: '3.8'

services:
  php-apache:
    build:
      context: ./app
      dockerfile: Dockerfile
    # Нет проброса портов в проде
    volumes:
      - ./app:/var/www/html
      - ./php/conf.d:/usr/local/etc/php/conf.d
      - ./sessions:/var/www/html/sessions
      - ./tmp:/tmp
    environment:
      - TZ=Europe/Moscow
      - PUID=1002
      - PGID=1002
    restart: always

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: bitrix
      MYSQL_USER: bitrix
      MYSQL_PASSWORD: bitrix
      MYSQL_ROOT_PASSWORD: qwerty123
    volumes:
      - ./mysql/data:/var/lib/mysql
      - ./mysql/docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d

  pma:
    image: phpmyadmin/phpmyadmin
    restart: always
    # Нет проброса портов в проде
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: qwerty123
      TZ: Europe/Moscow
    depends_on:
      - db 
```

# docker-compose.yml

```
version: '3.8'

services:
  php-apache:
    build:
      context: ./app
      dockerfile: Dockerfile
    ports:
      - "80:80"
    volumes:
      - ./app:/var/www/html
      - ./php/conf.d:/usr/local/etc/php/conf.d
      - ./sessions:/var/www/html/sessions
      - ./tmp:/tmp
    environment:
      - TZ=Europe/Moscow
    restart: always

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: bitrix
      MYSQL_USER: bitrix
      MYSQL_PASSWORD: bitrix
      MYSQL_ROOT_PASSWORD: qwerty123
    volumes:
      - ./mysql/data:/var/lib/mysql
      - ./mysql/docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d

  pma:
    image: phpmyadmin/phpmyadmin
    restart: always
    ports:
      - "3008:80"
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: qwerty123
      TZ: Europe/Moscow
    depends_on:
      - db

```

### Dockerfile

```
FROM php:8.1-apache

# Включение модуля mod_rewrite
RUN a2enmod rewrite
RUN docker-php-ext-install mysqli pdo_mysql

# Установка GD и FreeType
RUN apt-get update && apt-get install -y \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd

# Установка временной зоны
ENV TZ=Europe/Moscow

# Команда запуска Apache (по умолчанию)
CMD ["apache2-foreground"]

```

### php/conf.d/custom.ini
```
extension=mysqli
extension=pdo_mysql
extension=gd
session.save_path = "/tmp"
session.save_handler = files
session.auto_start = 1
memory_limit = 512M
date.timezone = Europe/Moscow
display_errors = Off

```