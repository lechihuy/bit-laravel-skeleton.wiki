To register a service in your application, we have two approaching:

You can register it in `config/app.php` file, specifically right at 'providers' key.
```php
'providers' => [
/*
         * Application Service Providers...
         */
        App\Providers\AppServiceProvider::class,
        App\Providers\AuthServiceProvider::class,
        // App\Providers\BroadcastServiceProvider::class,
        App\Providers\EventServiceProvider::class,
        App\Providers\RouteServiceProvider::class,
        App\Services\Admin\Providers\AdminServiceProvider::class,
]
```

