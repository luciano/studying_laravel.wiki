## Building administrator login
> Sample of app created in the [Multiple Authentication in Laravel ]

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

Create Controller for the Admin:

```bash
php artisan make:controller AdminController
```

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

The default login page is for users. Create a controller for the logins, to separate `admin` logging in and `user`

Create an admin login controller with `artisan`: 

```bash
php artisan make:controller Auth/AdminLoginController
```

Use the middleware to make the admin's login

```php
class AdminLoginController extends Controller
{

    public function __construct() 
    {
        $this->middleware('guest:admin');
    }

    public function showLoginForm() 
    {
        return view('auth.admin-login'); 
    }

    public function login(Request $request) 
    {
        // validate the form data
        $this->validate($request, [
            'email' => 'required|email',
            'password' => 'required|min:6'
        ]);

        // attempt to log user in
        if(Auth::guard('admin')->attempt(['email' => $request->email, 'password' => $request->password], $request->remember))
        {
            // if successful, then redirect to their intened location
            return redirect()->intended(route('admin.dashboard')); // can use when redirect... track the user back where they were when then login pops up
        }

        // if unsuccessful, ten redirect back to the login with the form data
        return redirect()->back()->withInput($request->only('email', 'remember')); // send back to login page
    }
}
```

Create the routes for the admin:

```php
// group the same urls beginnings
Route::prefix('admin')->group(function() {
    Route::get('/login','Auth\AdminLoginController@showLoginForm')->name('admin.login');
    Route::post('/login','Auth\AdminLoginController@login')->name('admin.login.submit');
    Route::get('/', 'AdminController@index')->name('admin.dashboard');
});
```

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

#### Custumize logout function

See [commit](https://github.com/luciano/studying_laravel/commit/ec3551f88327bfa95f935fda5ded806afd5bbf82)

#### Middleware

Control the redirect to the proper place when `admin` or `user`, if try to access `/admin` without login, go to the `Admin Login`, if tries to access the `/home` go to the user login. In order to do that redirect make the following changes:

Go to `app/Exceptions/Handler.php` and override the `unauthenticated` function as following:

```php
protected function unauthenticated($request, AuthenticationException $exception)
{
    if ($request->expectsJson()) {
        return response()->json(['message' => $exception->getMessage()], 401);
    }

    // send for the right login page according to the guard instead of sending for the user login
    $guard = array_get($exception->guards(), 0);

    switch ($guard) 
    {
        case 'admin':
            $login = 'admin.login';
            break;
        default:
            $login = 'login';
    }

    return redirect()->guest(route($login));
}
```

If the user or admin is logged and tries to access the login page again, redirects for the right place, whether `user` or `admin` go to the right 'home' page of each type of user. In the `handle` of the `RedirectIfAuthenticated.php` file make that filter of which `guard` is accessing:

```php
public function handle($request, Closure $next, $guard = null)
{
    switch ($guard) 
    {
        case 'admin':
            if (Auth::guard($guard)->check()) {
                return redirect()->route('admin.dashboard');
            }
            break;
        default:
        if (Auth::guard($guard)->check()) {
            return redirect('/home');
        }         
    }

    return $next($request);
}
```


#### Using component module

Use the directive:

```blade
@component('components.who')    
@endcomponent
```

It needs to be inside the `view` folder of the project


In the file `who.blade.php` inside the `components` folder, check the current user.


#### Forgot my Password

Initially, there is the forgot password for normal users, so it's needed to create for the other types of user, in this case, the `admin` user.

The steps of forgot password is:

0. Click the "Forgot Your Password" link
1. User Fills our request form
2. User gets email with reset link
3. User reconfirms email, choose new password
4. Submitted form resets passwod in DB and user is logged in


In the code: (need to costumize the urls to the prefix `admin`)

1. Step 1: Show the request form using the view 
```
   [GET] password/reset
   ForgotPasswordController
   @showLinkRequestForm

   email.blade.php
```

2. Step 2: submitted form, send a post with the data and send email
```
   [POST] password/email
   ForgotPasswordController
   @sendResetLinkEmail

   ResetPasswordNotification
```

3. Step 3: the email send a link with a token (generated at step 2), set new password here
```
   [GET] password/reset/{token}
   ResetPasswordController
   @showResetForm

   reset.blade.php
```

4. Step 4: does everything, to reset the password and log in the user and redirect
```
   [POST] password/reset
   ResetPasswordController
   @reset
```

##### Controllers Setup 

Making the two controllers needed for the Admin. Duplicate the controllers already existed of the user in the `password` folder. **Rename the classes to match the file name**

If it generates an error with the duplicates, run `composer dump-autoload` to refresh everything.

Make the follows imports:

In the `AdminForgotPasswordController` file:
```php
use Password;
```

In the `AdminResetPasswordController` file:
```php
use Illuminate\Http\Request;
use Password;
use Auth;
```

In the `AdminResetPasswordController` file, correct the `redirectTo` to the right home page.

Use the correct guard in the constructor of the files:

```php
public function __construct()
{
   $this->middleware('guest:admin');
}
```

##### Password brokers

Configure the controllers to work with the admin information. Use password brokers to identify the type of user these controllers have access. The `config/auth.php` that was configured before, we put the `admin` provider in the `passwords`

To define this in the Controller create a protected function, to tell Laravel which broker use for this type of this controller. Add in both controllers:

```php
protected function broker() 
{
    return Password::broker('admins');
}
```

In the `AdminResetPasswordController` file define the guard to use when logging the user in, create the function:

```php
protected function guard() 
{
    return Auth::guard('admins');
}
```

##### Password Reset Routes

Create the routes for the `admin` prefix, to do it, run `php artisan route:list` and copy the four methods and put in the admin prefix, in the `web.php`  file:

```php
// password routes
Route::post('/password/email','Auth\AdminForgotPasswordController@sendResetLinkEmail')->name('admin.password.email');
Route::get('/password/reset', 'Auth\AdminForgotPasswordController@showLinkRequestForm')->name('admin.password.request');
Route::post('/password/reset','Auth\AdminResetPasswordController@reset');
Route::get('/password/reset/{token}', 'Auth\AdminResetPasswordController@showResetForm')->name('admin.password.reset');
```

##### Password Reset Views

Go to `views` and customize the views inside `password` folder. Duplicate the files already there to be an admin. The only change is the `route` to match the route with `admin` prefix. Fix the link when clicking on `Forgot Password` in the `admin-login.blade.php`

##### Putting all together

1. Step 1: `showResetForm` override this method inheritance from `PasswordResetEmails`. Go to `laravel > framework > src > Illuminate > Foundation > Auth > SendsPasswordResetEmail.php`. Copy the method and change the view that it renders. In the file `AdminForgotPasswordController`:

```php
public function showLinkRequestForm()
{
   return view('auth.passwords.admin-email');
}
```

2. Step 2: `sendResetLinkEmail` will send the email, but to do that need to use the notification to send the right **broker**, because of this is must set the `broker()`. Then modify inside the model to customize the function `sendPasswordResetNotification` it's responsible for sending the email, and it's in the `Model`. Create another notification specify for admins. To override the original that is for users.

```php
public function sendPasswordResetNotification($token)
{
    $this->notify(new AdminResetPasswordNotification($token));
}
```

Use the terminal to create the `AdminResetPasswordNotification` with:

```
php artisan make:notification AdminResetPasswordNotification
```

There will be a new folder `Notification` and inside it the is the real message to send the email. In the file:
   - Create token
   - Create URL

To access the token create a variable for it and put the following constructor to accept the token as a parameter

```php
public $token;

public function __construct($token)
{
   $this->token = $token;
}
```

Import the notification to use it in the `Admin` model file.


In the `AdminResetPasswordControllers` the following steps:

3. Step 3: Override the method `showResetForm` as step 1. Adjust the view to go to the right view;

```php
public function showResetForm(Request $request, $token = null)
{
   return view('auth.passwords.admin-reset')->with(
       ['token' => $token, 'email' => $request->email]
   );
}
```

4. Step 4: receives the request and process it. Only need to have the `guard()`, `broker()` and `redirectTo`. **Configure the email server** in the .env file. **mailtrap.io** DOESN'T WORK IN PRODUCTION. Need a real email service.


   [Multiple Authentication in Laravel]: <https://www.youtube.com/watch?v=iKRLrJXNN4M&list=PLwAKR305CRO9S6KVHMJYqZpjPzGPWuQ7Q>