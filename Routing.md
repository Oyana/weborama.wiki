#Route system

Weborama include a simple routing system that use the `routes.php` file to link URI and controller method.

In the route file, you can specify you URI (with the beginning '/') and then, the controller and the method to call :

    $routes = [
	    "/"=>"IndexController@index",
	    "/home"=>"IndexController@home",
    ];

POST requests are automatically handled with this method structure : `postMethod()`. In our exemple, we can handle the POST request of the page `/home` by creating a `postHome()` in the IndexController controller.