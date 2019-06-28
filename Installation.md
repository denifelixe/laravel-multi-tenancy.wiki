# Installation

1. Clone the repository to your empty project folder (the folder must be in apache vhost document root). Go to inside your empty project folder and then type `git clone https://github.com/denifelixe/multi-tenancy.git .` in your terminal/cmd.

2. create `.env` file by copying the content from `.env.example`.
>Fill :  
>`APP_NAME=` with the application name you desire.  
>`APP_ROOT_DOMAIN=` with your localhost domain you set in your vhosts and local DNS, example: `myproject.local`.
>
>`DB_CONNECTION=` with your database connection driver. see here for supported driver.  
>`DB_HOST=` with your database host, example: `127.0.0.1` for localhost database.  
>`DB_PORT=` with your database port.  
>`DB_DATABASE=` with your database name.  
>`DB_USERNAME=` with your database username.  
>`DB_PASSWORD=` with your database password.  

3. Run `composer install` or `composer update`.

4. run `php artisan key:generate`.

***

## Migrations 

There are 2 database migrations type used in this project, the `master` and `tenant` migrations. They're separated in each folder inside `database/migrations`.

1. First, we need to migrate the master database before we able to migrate the tenant database. Run `php artisan migrate:master` to migrate the master database. 

2. 