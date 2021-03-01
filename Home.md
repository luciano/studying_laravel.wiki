### Getting Started

- Download [Composer]
- Install Composer: `composer create-project laravel/lavavel myapp`
- `composer install`
- To make composer global on Linux: `mv composer.phar /usr/local/bin/composer`
- Add V-host and host files

**Some Artist commands**

```sh
php artisan list -> show all available commands
php artisan help migrate ->  help in some command
php artisan make:controller TodosController -> make different things, create TodosController
php artisan make:model Todo -m -> -m is for migration of the model
php artisan make:migration add_todos_to_db -table=todos ->  make migration with name
php artisan migrate -> run migration file
php artisan tinker -> run tinker to interact with database
```

**Eloquent ORM**: makes querying and working with DB


### Create a new Project

composer create-project laravel/laravel name_project

**Configure Machine**

Configure apache to see the folder public of the project

Create file: 
`cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/lsapp.dev.conf`

On linux the follow code is need in the `.conf` file:

```sh
<Directory /var/www/html/lsapp/public >
	AllowOverride All
</Directory>
```

**Configure the rotes and names**

Run in terminal: 
```sh
a2ensite lsapp.dev.conf
a2dissite 000-default.conf
systemctl reload apache2
```

Edit the file `/etc/hosts` to insert the domain created to load the developing site.

[Tutorial Apache Virtual Hosts] to configure apache and note: .dev doesn’t work on Chrome


**Configure Laravel project - first configuration of an already existing project**

```
Run composer install or php composer.phar install

Run php artisan key:generate

Run php artisan migrate

Run php artisan db:seed to run seeders, if any.

Run php artisan serve
```


***

### Reference

1. [Tutorial Apache Virtual Hosts]

[//]: # (a comment)

   [Tutorial Apache Virtual Hosts]: <https://digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-debian-8>