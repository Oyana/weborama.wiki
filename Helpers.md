> [framework/helpers/Helpers.php](https://github.com/Oyana/weborama/blob/master/framework/helpers/Helpers.php)

Some handy helpers are available for you to use. They are global functions, that you can use everywhere, without restriction.

Currently, there's only a few of them :
* `asset($url)` : Return the path of your URL inside the /public/ directory (helpfull for JS or CSS loading) 
* `stored($url)` : Return the path of your URL inside the /storage/ directory (helpfull for image loading) 
* `route($routename)` : Return the URL corresponding to your $routename
* `redirect($routename, $savedDatas = array())` : Redirect you to the wanted route. You can pass some datas that you want to keep with you.
