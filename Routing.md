# Route system 
> [framework/routing/Routing.php](https://github.com/Oyana/weborama/blob/master/framework/routing/Routing.php)

Weborama include a simple routing system that use the `routes.php` file to link URI and controller method.

In the route file, you can specify your URI (with the beginning '/') and then, the controller and the method to call :

    $routes = [
	    "/"=>"PageController@index",
	    "/home"=>"PageController@home",
	    "/page/create"=>"PageController@create",
    ];

POST requests URI are automatically handled. They are the same as the GET request, but they will call another method in your controller.

Here, the `/page/create` call `PageController@create` in GET but call `PageController@postCreate` in POST.