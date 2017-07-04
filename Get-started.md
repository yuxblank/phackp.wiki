# Let's go!
## with composer
`composer require yuxblank/phackp`

or get phackp-bone (provides a basic project stub)

`composer require yuxblank/phackp-bone`

## Create configuration folder
All the .php files here will be parsed on bootstrap. Each file must return an associative array. (you can made one single file or many as you need).

**Example config.php**

`<?php`

`return [`
`app.globals => [`
    `"APP_NAME" => "phackp-bone",`
    `"APP_VERSION" => "0.1",`
    `"AUTHOR" =>`
        `[`
            `"NAME" => "Name",`
            `"EMAIL" => "email@devexample.com"`
        `],`
    `"APP_MODE" => "DEBUG",`
    `'APP_URL' => 'http://localhost:7000',`
 `  ],`
    `'INJECT_QUERY_STRING' => true,`
    `'SESSION' =>`
        `[`
            `'LIFETIME' => 1024,`
            `'USE_COOKIES' => true,`
            `'NAME' => 'pHackp-session',`
            `'COOKIE' =>`
                `[`
                    `'PATH' => '/',`
                    `'DOMAIN' => '',`
                    `'SECURE' => isset($_SERVER['HTTPS']),`
                    `'HTTP_ONLY' => false`
                `]`
        `],`

    `"GZIP" => false,`

    `'USE_DATABASE' => true,`

    `// change default project-level namepsaces`

    `'NAMESPACE' =>`

        `[`

            `'CONTROLLER' => 'controller\\',`

            `'MODEL' => 'model\\',`

        `],`

    `'VIEW' =>`

        `[`

            `'ROOT' => 'src/view',`

            `'HOOKS' =>`

                `[`

                    `'FOOTER' => 'tags/footer.php'`

                `]`

        `],`

    `"DATABASE" =>`

    `[`
        `"ID"      => "default",`
        `"DRIVER"  => "mysql",`
        `"HOST"    => "localhost",`
        `"PORT"    => "",`
        `"USER"    => "root",`
        `"PSW"     => "",`
        `"NAME"    => "phackp",`
        `"OPTIONS" => [],`
    `]`

`];`
### Make routes file
**Example routes.php**

`<?php`

`return [`

    `'ROUTES' => [`

        `'GET' => [`

            `[`

                `'url' => '/',`
                `'method' => 'index',`
                `'class' => \controller\App::class,`
                `'alias' => 'home'`

            `], `
            `[`
                `'url' => '/page/{id}',`
                `'method' => 'page',`
                `'class' => \controller\App::class,`
                `'alias' => 'page'`

            `], `

        `],`

        `'POST' => [`

        `],`

        `'PUT' => [`

        `],`
        `'PATCH' => [`

        `],`

        `'DELETE' => [`

        `],`

        `'HEAD' => [`

        `],`

        `'OPTIONS' => [`

        `],`

        `'ERROR' => [`

            `404 =>`

                `[`
                    `'url' => '404',`
                    `'method' => 'todoNotFound',`
                    `'class' => Todo::class`
                `],`

            `500 =>`

                `[`
                    `'url' => 'error',`
                    `'method' => 'toDoOnException',`
                    `'class' => Todo::class`
                `],`

        `]`

    `]`

`];`

# Let's code!
if you're using apache http write a .htaccess file on the root with:

`Options -MultiViews

    RewriteEngine On

    RewriteCond %{REQUEST_FILENAME} !-f

    RewriteRule ^ index.php [QSA,L]`

Create a index.php file on the root.

`<?php`

`$loader = require __DIR__ . '/vendor/autoload.php';`

`$App = yuxblank\phackp\core\Application::getInstance();`

 // get the Application container

`$App->bootstrap(__DIR__, '/path of config folder');`
 // set the root dir (path of config must be relative after __DIR__

`$App->registerService(\yuxblank\phackp\services\ErrorHandlerProvider::class);` 
// register pHackp error handler if you want

`$App->run(); `// fun starts! 

That's all.
Just run the server on the specified url (watch APP_URL) on the root and you'll get on the "/" route. (Class + Method is the invoke)