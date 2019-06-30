# MacOS/OSX

## MAMP

If you use MAMP you can follow this step.

We need to set the localhost DNS for local development environment. This step makes you can access your localhost with domain anything you like, for example `http://anythingyoulike.dev` or `http://myproject.local`. Why we need to to this? because our project use subdomain like `http://tenant1.myproject.local` for identifying the tenant, in this example `tenant1` will be identified.

**I. Set your local DNS**
1. Open your _MAMP > Preferences... > Ports_. Set your Web & MySQL ports to 80 & 3306.
2. Open your terminal and type `sudo nano /private/etc/hosts` (type your mac password if asked).
3. You can see all the local DNS list you have. Add one with anything you want begin with _127.0.0.1_ and then your desire domain for example _myproject.local_ like this `127.0.0.1 myproject.local`.
>Notes:  
> Google Chrome Browser starting with version >=63 now forces all `.dev` domains to use **HTTPS**. There is no workaround and they are apparently not changing this.  
> for prevent the unexpected behaviour, you need to enable HTTPS for it. Or if you won't, you can use another TLD like `.test` or `.local`.  
> References:  
> https://webdevstudios.com/2017/12/12/google-chrome-63/  
> https://laravel-news.com/chrome-63-now-forces-dev-domains-https  
> https://stackoverflow.com/questions/47768289/chrome-redirects-dev-to-https  
4. Save & Exit (Hit _Control+x_ and hit _Y_ then hit _return/enter_).

**II. Set your Apache Vhost Configuration**
1. Open the _/Applications/MAMP/conf/apache/httpd.conf_ file.
2. Find this line
> \# Virtual hosts <br>
> #Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf

and uncomment (remove the hash) in `Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf` to become like this

> \# Virtual hosts  
> Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf

3. Open the _/Applications/MAMP/conf/apache/extra/httpd-vhosts.conf_ file
4. Add this to your _http-vhosts.conf_ file 
> <VirtualHost *:80>  
>&emsp;&emsp;DocumentRoot "/directory/to/your/project/public/folder"  
>&emsp;&emsp;ServerName myproject.local  
>&emsp;&emsp;<Directory "/directory/to/your/project/public/folder">  
>&emsp;&emsp;&emsp;&emsp;Options Indexes FollowSymLinks  
>&emsp;&emsp;&emsp;&emsp;AllowOverride All  
>&emsp;&emsp;&emsp;&emsp;Require all granted  
>&emsp;&emsp;<\/Directory>  
><\/VirtualHost>
>
> <VirtualHost *:80>  
>&emsp;&emsp;DocumentRoot "/directory/to/your/project/public/folder"  
>&emsp;&emsp;ServerAlias *.myproject.local  
>&emsp;&emsp;<Directory "/directory/to/your/project/public/folder">  
>&emsp;&emsp;&emsp;&emsp;Options Indexes FollowSymLinks  
>&emsp;&emsp;&emsp;&emsp;AllowOverride All  
>&emsp;&emsp;&emsp;&emsp;Require all granted  
>&emsp;&emsp;<\/Directory>  
><\/VirtualHost>

Notes: 
>The line:  
> ><Directory "/directory/to/your/project/public/folder">  
> >&emsp;&emsp;Options Indexes FollowSymLinks  
> >&emsp;&emsp;AllowOverride All  
> >&emsp;&emsp;Require all granted  
> ><\/Directory> 
> > 
> is use for laravel `.htaccess` to modified the requested url in application. If you use laravel project and don't put that line , you will get the 404 `The requested URL was not found on this server` error message. References: https://stackoverflow.com/questions/28242495/laravel-the-requested-url-was-not-found-on-this-server  

> But, if after you put that line and you got the 500 error message, check your apache's error log in _/Applications/MAMP/logs/apache_error.log_ file. Open the file and see the latest error message. If the message was `configuration error:  couldn't perform authentication. AuthType not set!` then the solution is _remove_ the line that says:  
> >Require all granted
> >
> Because it's only needed on Apache >=2.4 (Maybe you use the different and older apache version). References: https://stackoverflow.com/questions/21265191/apache-authtype-not-set-500-error
>
> Also dont forget to make sure you have [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) enabled.  
> In Linux OS you can run `sudo a2enmod rewrite`.  
> References: https://stackoverflow.com/questions/28242495/laravel-the-requested-url-was-not-found-on-this-server

5. Restart your MAMP and you're ready to go. Try to access `http://myproject.local` in your browser.


***
