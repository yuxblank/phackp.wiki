#Creating a controller 

### 1. Create class
  Controllers must be subclass \yuxblank\phackp\core\Controller::class or an implementation of
  yuxblank\phackp\core\api\ApplicationController::class.
  Extending Controller is the best option, since controller actually implements the methods of the ApplicationController
  interface.

Create a class following the sublclass or implementation guide. (see above)
``` php
<?php
namespace controller;
class App extends Controller
```

### 2) Inject dependencies
  Controllers of your application may have dependecies, both from phackp or 3rd party or even your project.
  The best way to inject depdencies is to use class constructor because it's simplify unit test.
 
  A common example could be:
``` php
<?php
namespace controller;
class App extends Controller
  private $router;
  private $view;
  private $session;
  
  public function __construct(Router $router, View $view, Session $session, ServerRequestInterface $serverRequest)
  {
      parent::__construct();
      $this->router = $router;
      $this->view = $view;
      $this->session = $session;
  }
```
All those dependencies are autowired from the container, sou you never need to pass them directly just use type hint.

ServerRequestInterface for instance it's managed by framework lifecycle, you just inject the current request.

Dependencies own dependencies again are resolved by the container.

### 3) Create a method to route to
we are going to route index (/) to our class method using the pHackp Router. 

First of all we need to add the route configuration into the routes.php file, that is injected to the router class.
``` php
  'routes' => [
        'GET' => [
            [
                'url' => '/',
                'method' => 'index',
                'class' => \controller\App::class,
                'alias' => 'home'
            ],
```
Then we create the index method in our \controller\App::class.


The signature of the called method is free, you can inject the current ServerRequest or any other dependency. (although it's better to inject on constructor)
``` php
    public function index(ServerRequestInterface $serverRequest)
    {
    
    } 
```  
The action method can be both void or returning a ServerResponseInterface instance. If return a ServerResponse,
pHackp will then manage the emission of the response.

The serverRequest it's actually injected from the HttpKernel of the framework so all values of the current request are already set.
pHackp middlewares have already parsed the request body if any at that stage.

Also Router parameter (defined in route's url placeholders as {name}) are available as queryParameters.

For example:
``` json
 [
                'url' => 'blog/title/{id}',
                'method' => 'showPost',
                'class' => \controller\App::class,
                'alias' => 'blogpost'
            ],
```

The {id} wildcard is parsed as a queryParam, so:

``` php
    public function showPost(ServerRequestInterface $serverRequest)
    {
       $id = $serverRequest->getQueryParams()['id'];
    } 
```  
Will be the {id} part of the URI.