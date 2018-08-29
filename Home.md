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


[//]: # (a comment)

   [laravel collective]: <https://laravelcollective.com/>
   [Laravel Ckeditor]: <https://github.com/UniSharp/laravel-ckeditor>