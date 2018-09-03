## Building administrator login

Create the project with `composer`:

```bash
composer create-project --prefer-dist laravel/laravel name_project
``` 

Initially make the basic user authentication with `artisan`:

```php
php artisan make:auth
```

Configure the `.env` file to the DB of your application

Create a migration to create admin table:

```php
php artisan make:migration create_admins_table --create=admins
```

`--create=table_name` settes that up in the migration and makes the job easier, so the flag creates the following in the migrations file:

```php
/**
 * Run the migrations.
 *
 * @return void
 */
public function up()
{
    Schema::create('admins', function (Blueprint $table) {
        $table->increments('id');
        $table->timestamps();
    });
}
```

Put the information for the `admins` table, copying the user table and run `migrate`:

> Note: To avoid the error `SQLSTATE[42000]: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes (SQL: alter table users add unique users_email_unique(email))` setts this up in the `AppServiceProvider.php` file:
> 
```php 
use Illuminate\Support\Facades\Schema;

public function boot()
{
    Schema::defaultStringLength(191);
}
```

```php
php artisan migrate
```

#### Creating Model for the Admin's table and Guard

Duplicate the `User.php` file and adaptate it for `Admin` and set up a guard.

Go to `config/auth.php` 

Laravel has multiple ways to log people in, we call each of these `guards` by default there are two guards, `web` and `api` guards. We can define as many as we want of guards. If doesn't specify a guard, it'll use the `web` one by default. The guard can be defined when use `Auth::check($credentials)` if not specify a guard, Laravel use the setting in the `default` into the `config/auth.php` file.  To use the specify guard use `Auth::guard('admin')->check($credentials)`

Provider does how to talk with the DB, there are two drivers we can use, `Eloquent` and `Database` (using SQL directly).

Create a new provider for the `admins` in `config/auth.php`:

```php
'admins' => [
    'driver' => 'eloquent',
    'model' => App\Admin::class,
],
```

Create a `admin` guard as well:

```php
'admin' => [
    'driver' => 'session',
    'provider' => 'admins',
],
```

The `password_resets` table can be share with all the guards, it's just needed to configure it as following:

```php
'admins' => [
    'provider' => 'admins',
    'table' => 'password_resets',
    'expire' => 60,
],
```

Go to `Admin.php` model, and point it to work with the right guard doing it:

```php
protected $guard = 'admin';
```

#### Configure routes for users and admins only

Allows any user access the content:

```php
public function __construct()
{
    $this->middleware('auth');
}
```

To restrict it, use the guard with a colon:

```php
public function __construct()
{
    $this->middleware('auth:admin');
}
```

#### Logging as Admin

The default login page is for users. Create controller for the logins, to separete `admin` logging in and `user`


Creating an admin user with `Tinker`:

```bash
>>> $admin = new App\Admin
=> App\Admin {#2863}
>>> $admin->name = 'Admin Sytem'
=> "Admin Sytem"
>>> $admin->email = 'admin@admin.com'
=> "admin@admin.com"
>>> $admin->password = Hash::make('123456')
=> "$2y$10$heljZP1NDCzbJo5JADH4qenX.fJo1CloR2wuk6HH4T.wvIUEJcCta"
>>> $admin->job_title = 'Owner'
=> "Owner"
>>> $admin->save()
=> true
>>> 
```
