# Definition

Routes are heart of NewLoGD and are connecting "API paths" accessible via an URL with an appropriate controller which delivers the requested content. In the official language, we try to distinguish between a path (the requested URL, so to speak) and the route (which is the connection between the path and the controller). Furthermore, the route not only connects these two parts but also limits the request method - this enables to connect the same path to different controllers based on the request method.

# Usage

Routes are defined in the file "app/http/routes.php". We distinguish between static routes matching only one possible path and dynamic routes which matches a whole set of paths defined by placeholder elements.

## Static routes
```$app->addRoute(A\GET, "/", "MainController@run");```

In this example, the application is ordered that all ```GET``` requests going to ./ have to be answered by the ```MainController``` class (saved in "app/http/controllers/MainController.php") by using the run() method. ```NewLoGD\Application``` creates an instance of the ```MainController``` supplying it with basic informations (such as a reference to itself as well as to the ```HttpResponse``` object) and calls then the ```->run()``` on this method.

```MainController->run()``` returns an array containing some very basic information about the application - version number, game title, whether the user has been authorized or not.

## Dynamic routes
```$app->addRoute(A\GET, "/user/{id}", "UserController@getUser");```

Dynamic routes are an important tool to offer the ability to fetch more informations about certain database entries.

## Adding whole groups of routes