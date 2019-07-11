### PHP Framework ###
Laravel 5.8.28

### Server Requirements

* PHP >= 7.1.3
* BCMath PHP Extension
* Ctype PHP Extension
* JSON PHP Extension
* Mbstring PHP Extension
* OpenSSL PHP Extension
* PDO PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension

### Installing energotour

1. Clone GitHub repo for this project locally

    ```git clone https://github.com/DmitriiSmolkin/energotour```
2. cd into your project

    ```cd energotour```
3. Install Composer Dependencies

    ```composer install```
4. Install NPM Dependencies

    ```npm install```
5. Create a copy of your .env file

    ```cp .env.example .env```
6. Generate an app encryption key

    ```php artisan key:generate```
7. Create an empty database for our application

    Create an empty MySQL database for your project using the database tools you prefer

8. In the .env file, add database information to allow Laravel to connect to the database

9. Migrate the database

    ```php artisan migrate```
10. Seed the database

    ``` php artisan db:seed```

