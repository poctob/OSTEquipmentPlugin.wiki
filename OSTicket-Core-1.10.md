## OSTicket Installation

1. Download OSTicket [http://osticket.com/download/go?dl=osTicket-v1.10.zip](http://osticket.com/download/go?dl=osTicket-v1.10.zip)
2. Follow the installation guide to install [http://osticket.com/wiki/Main_Page](http://osticket.com/wiki/Main_Page)
3. Disable SELinux if there is an issue with ost-config.php permissions (Fedora/CentOS/RedHat)

    `sudo setenforce 0`

## Laravel Installation
1. Direction can be found at this link [https://laravel.com/docs/5.4#installing-laravel](https://laravel.com/docs/5.4#installing-laravel)
2. Create new laravel project

    `laravel new eqp`

3. Adjust permissions on cache and storage directories:

    `chmod -R 777 eqp/storage/`

    `chmod -R 777 eqp/bootstrap/cache`

4. Generate new application key:

   `php artisan key:generate`


