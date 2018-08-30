### Getting Started

- Download [Composer]
- Install Composer: `composer create-project laravel/lavavel myapp`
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

Tutorial to configure apache and note: .dev doesn’t work on Chrome
https://digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-debian-8

### Pages Controller

To routing the pages it’s better to use a controller over the direct path of the php file
To create a controller use the following command:

`php artisan make:controller name_controller`

The controller will be created at `app/Http/Controllers`

Create methods inside the controller and the load the `.blade.php` files

The router call an function from the controller and the controller load a `.blade.php` file from the views 


### Templates and Compiling assert

Create a variable for the template

Use the language mark of laravel

```blade
@yeild(‘name_identify’)

@extends(‘name_folder.name_file’) 

@section(‘name_identify’)
@endsection

@if
@endif

@foreach (array as item)
@endforeach
```



**Assert**

Laravel includes bootstrap by default
The files in public is auto generated

To input the public css in the project view use:
`<link rel="stylesheet" href="{{asset('css/app.css')}}" />`

That `app.css` is auto generate with `npm`

To add an custom css file and generate the `app.css` public

[Install npm](https://linuxhint.com/install_npm_debian/)

Install dependences: `npm install`

To create files into the folder -> `sass`
Begin the file’s name with  `_name.scss`
And import this file in `app.scss`

Run this command to reload the public asset files
`npm run dev`

Or `npm run dev`  to watch the files all the time looking for changes

Create the Database, without creating tables in it

On the terminal it’ll be created by migration

```sh
# (not needed because will be created after the Model automatically to handle the DB requests)
php artisan make:controller PostsController
```

Create Model and the -m is to create a table from that model

`php artisan make:model Post -m`

Go to `.env` and configure the database settings

To avoid an error with the string field during the migration, do the following in the file `app/Providers/AppServiceProvider.php`:

`Schema::defaultStringLength(191);`

To make the migration (create the tables into the DB), maybe will be need to give permission to the log file `storage/logs/laravel.log`

`php artisan migrate`

**Tinker** is use to insert and modify data into the DB

`php artisan tinker`

It’ll be open a shell, in the shell we can interact with the DB

Open the model by:

`App\Post (name model)`

`App\Post::count()`

Create an instance for the model

`$post = new App\Post()`

Inserting data into the DB through the tinker:

```sh
$post->title = 'Post One'=> "Post One"
>>> $post->body = 'this is the post body'=> "this is the post body"
>>> $post->save()
=> true
```

Use save to send to the DB the data created

Creating functions for the Model Posts in the Controller, creating the controller automatically from the Model 

`php artisan make:controller PostsController --resource`

List all the routes of the app

`php artisan route:list`

Create all routes for the routes we need for the functions in the controller
`Route::resource(‘posts’, ‘PostsController’)`

### Fetching Data with Eloquent

It's possible to change the table name and the primary key field name and deactivate the timestamps by specifying it in the file `Post.php`, it's the model of the table, this model use the Eloquent and it will be used in the controller later on.

```php
// To change the fields and table name specify here the new name, but not needed
// Table name
protected $table = 'posts';
// Primary Key
public $primaryKey = 'id';
// Timestamps
public $timestamps = true;
```

In the file `PostsController.php`: import the model `use App\Post;` to be able to use Eloquent to fetch data from the DB. The following commands are from the Eloquent:

```php
// fetch all data in the table with Eloquent
$posts = Post::all();

// get the data ordered by some field. It's needed the get() at the end
$posts = Post::orderBy('title', 'desc')->get(); // asc or desc

// get individual post: use Post:: (because its a model)
$post = Post::where('title', 'Post Two')->get();

// limiting posts, usign take()
$posts = Post::orderBy('title', 'desc')->take(1)->get();

// loading view with the posts from the DB
return view('posts.index')->with('posts', $posts);
```

To create your own SQL queries it is needed to import the `use DB;` and use as follows:

```php
// using SQL, but it's better to use Eloquent most common
$posts = DB::select('SELECT * FROM posts ORDER BY title DESC');
```

In the file `PostsController.php`, the method `show` is to show a specific item 

```php
public function show($id)
{
    // the id is passed for the function
    $post = Post::find($id); // find specific post and return it with Eloquent
    return view('posts.show')->with('post', $post);
}
```

Passing the data with `return view('posts.show')->with('post', $post);` we can use the data in the tamplates easily.

It's easy to paginate the content with Laravel, in the file `PostsController.php` use the function `->paginate(number` and use in the template `links()` as following:

```php
// pagination.. use  $posts->links() in the index.blade.php
$posts = Post::orderBy('title', 'desc')->paginate(10);
```

In the template:

```php
// using the variable with the all data fetch from the DB
{{$posts->links()}} 
```

### Forms and Saving Data

In order to create a post go to the url `lsapp.dev/posts/create` then the function `create` from file `PostsController.php` will be called. To create the form will be used [Laravel Collective] but can be use regular HTML. Open [Laravel Collective] and install with `composer` to use the syntax available. Those forms there are CSRF protection, to make sure the form was submitted from the application.

```sh
composer require "laravelcollective/html":"^5.4.0"
```

In the project, add the providers and aliases in the `config/app.php` file.

To add to the textarea na Editor, will be use the library [Laravel Ckeditor] and as before, install it with `composer` and add the service provider to the `app.php` file. In the HTML use the id `article-ckeditor` in the textarea to use the Editor. To **parse** the HTML in the file that shows the post use `{!! text !!}}` instead of ``{{ text }}}``.

### Edit and Delete Data

Edit button in the Post Page. It's needed to spoofy the POST request `{{Form::hidden('_method', 'PUT')}}` to make the request appropriate.

Delete make a post request and then the spoofy

### User Authentication

To create user authentication we just need to run an artisan command:

```bash
php artisan make:auth
```

It will enable the user module and the all the controllers, log system. But it will create a layout in `app.blade.php`, so if there is a file with this name, we need to rename or adjust the new file created with the command above. The log in and registration page are created automatically. Fix the navbar created as we wish.

Creating a `migration` to add an column to a table already existed. First create an migration, and the use the command migrate.

```sh
php artisan make:migration add_user_id_to_post
```

In the file create by the command edit the following functions to edit the DB:

```php
class AddUserIdToPost extends Migration
{
    /**
     * Run the migrations and it will be add to the table
     *
     * @return void
     */
    public function up()
    {
        Schema::table('posts', function($table) {
            $table->integer('user_id');
        });
    }

    /**
     * Reverse the migrations. Use rollback will delete the id
     *
     * @return void
     */
    public function down()
    {
        Schema::table('posts', function($table) {
            $table->dropColunm('user_id');
        });
    }
}
```

To run the migration created, use:

```sh
php artisan migrate
```

Change the function `store` post to reflect the new situation of the posts table. To save the current user id use the `auth()` as follows:

```sh
$post->user_id = auth()->user()->id;
```

### Model Relatioships

Go to the Models to create a relationship, to do that, all that is needed is to create a function in the Models related as follows:

In the `Post.php` file:
```php
public function user() {
    // a sigle post belongs to an user
    return $this->belongsTo('App\User');
}
```

In the `User.php` file:
```php
public function posts(){
    // a user has many posts
    return $this->hasMany('App\Post');
}
```

Simple like that, there is a relationship between the two Models.

To access the `id` of the current user use the call:

```php
$user_id = auth()->user()->id;
```

Because of the relationship created, to access the posts by an user just do:

```php
$user = User::find($user_id);
return view('dashboard')->with('posts', $user->posts);
// to ordenete the content
// return view('dashboard')->with('posts', $user->posts()->orderBy('created_at', 'desc')->get());
```

To access an user through the post is just do:

```blade
<small>Written on {{$post->created_at}} by {{$post->user->name}}</small>
```

### Access Control

The constructor call the middleware to check if the user is logged, so to block things for unlogged users, just create a constructor as follows:

```php
public function __construct()
{
    // create exceptions to the user see even unauthenticated
    $this->middleware('auth', ['except' => ['index', 'show']]);
}
```

To hide things if unlogged use the directives:

```blade
{
{{-- @guest is also available --}}
@auth
    {{-- Auth::id() == Auth::user()->id --}}
    @if(Auth::id() == $post->user_id)
        <a href="/posts/{{$post->id}}/edit" class="btn btn-default">Edit</a>

        {!! Form::open(['action' => ['PostsController@destroy', $post->id], 'method' => 'POST', 'class' => 'pull-right']) !!}
            {{Form::hidden('_method', 'DELETE')}}
            {{Form::submit('Delete', ['class' => 'btn btn-danger'])}}
        {!! Form::close() !!}
    @endif
@endauth
```

To check if the post belongs to the current user, can be done:

```php
// check for correct user
if (auth()->user()->id !== $post->user_id) {
    return redirect('/posts')->with('error', 'Unauthorized Page');
}
```


***

### Reference

1. [Course Laravel from Scratch]

[//]: # (a comment)

   [laravel collective]: <https://laravelcollective.com/>
   [Laravel Ckeditor]: <https://github.com/UniSharp/laravel-ckeditor>
   [Composer]: <https://getcomposer.org/download/>
   [Course Laravel from Scratch]: <https://www.youtube.com/watch?v=EU7PRmCpx-0&list=PLillGF-RfqbYhQsN5WMXy6VsDMKGadrJ->