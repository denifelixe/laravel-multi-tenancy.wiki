# Installation

1. Clone the repository to your empty project folder (the folder must be in apache vhost document root). Go to inside your empty project folder. Open terminal/cmd and pointing to inside your empty project folder and then type `git clone https://github.com/denifelixe/multi-tenancy.git .` in your terminal/cmd.

2. create `.env` file by copying the content from `.env.example`.
>Fill :  
>`APP_NAME=` with the application name you desire.  
>`APP_ROOT_DOMAIN=` with your localhost domain you set in your vhosts and local DNS, for example: _myproject.local_.
>
>`DB_CONNECTION=` with your master database connection driver. see [here](https://github.com/denifelixe/laravel-multi-tenancy/wiki/Requirements#database-connection-driver) for supported driver.  
>`DB_HOST=` with your master database host, example: `127.0.0.1` for localhost database.  
>`DB_PORT=` with your master database port.  
>`DB_DATABASE=` with your master database name.  
>`DB_USERNAME=` with your master database username.  
>`DB_PASSWORD=` with your master database password.  

3. Run `composer install` or `composer update`.

4. run `php artisan key:generate`.

***

## Migrations 

There are 2 database migrations type used in this project, the `master` and `tenant` migrations. They're separated in each folder inside `database/migrations`.

1. First, we need to migrate the master database before we able to migrate the tenant database. Run `php artisan migrate:master` for migrate the master's database. 

2. Go to your localhost, for example: _http://myproject.local_ and then click the `CREATE TENANT` button in the upper right side. 

3. Try to make one tenant, make sure to prepare the database first in your local database, and then click `Submit`.

4. After you redirect to the tenant's site, try to create new user in tenant by clicking `Register` button in the upper right side bar. Fill the credentials and then click "Register" in bottom to submit it.

5. You will see the `500|Server Error` error's page. That's because you haven't already migrate your tenant's database.

6. Go back to your terminal and run `php artisan migrate:tenant {your_recently_created_tenant_subdomain}` for migrate the tenant's database, for example: `php artisan migrate:tenant my_first_tenant`. 

6. Repeat the step 4.

7. If you're success and logged in and got the views `You are logged in!`, congratulations! You successfully completed the installation. From now on you can modify your local project just like you want.

8. Happy Coding! 

***
