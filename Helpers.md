> [framework/helpers/Helpers.php](https://github.com/Oyana/weborama/blob/master/framework/helpers/Helpers.php)

> [framework/display/Display.php](https://github.com/Oyana/weborama/blob/master/framework/display/Display.php)

> [framework/debug/Debug.php](https://github.com/Oyana/weborama/blob/master/framework/debug/Debug.php)

Some handy helpers are available for you to use. They are global functions, that you can use everywhere, without restriction.

Currently, there's only a few of them :

* `asset($url)` : Return the path of your URL inside the /public/ directory (helpfull for JS or CSS loading) 

* `stored($url)` : Return the path of your URL inside the /storage/ directory (helpfull for image loading) 

* `route($routename)` : Return the URL corresponding to your $routename

* `redirect($routename, $savedDatas = array())` : Redirect you to the wanted route. You can pass some datas that you want to keep with you.

* `view($view_name, $formatedData = array())` : Include the wanted view, that's located inside the `/views` directory. You can pass some datas to it. Each row of your array will be transformed to varaible, that you can access directly in your view.

* `debug()` : Display in a tree all argument you pass to it. You can pass as many argument as you want.
