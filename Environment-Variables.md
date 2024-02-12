## Loading

| env()                                | type   | config()                             |
|--------------------------------------|--------|--------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_LOAD_VIEWS`  | `bool` | `playground-login-blade.load.views`  |
| `PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` | `bool` | `playground-login-blade.load.routes` |

`PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` must be enabled to load the routes in the application (unless published to your app - the control for this is in the [ServiceProvider.php](https://github.com/gammamatrix/playground-login-blade/blob/develop/src/ServiceProvider.php))

## Middleware

The middleware values can be customized. See the default values on the command line with: `artisan about`

| env()                                       | type    | config()                                |
|---------------------------------------------|---------|-----------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_MIDDLEWARE_AUTH`    | `mixed` |`playground-login-blade.routes.auth`     |
| `PLAYGROUND_LOGIN_BLADE_MIDDLEWARE_DEFAULT` | `mixed` | `playground-login-blade.routes.default` |
| `PLAYGROUND_LOGIN_BLADE_MIDDLEWARE_GUEST`   | `mixed` | `playground-login-blade.routes.guest`   |

## Routes

All routes are enabled by default in the base Playground package.

| env()                                    | type   | config()                                 |
|------------------------------------------|--------|------------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_ROUTES_CONFIRM`  | `bool` | `playground-login-blade.routes.confirm`  |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_FORGOT`   | `bool` | `playground-login-blade.routes.forgot`   |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_LOGIN`    | `bool` | `playground-login-blade.routes.login`    |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_LOGOUT`   | `bool` | `playground-login-blade.routes.logout`   |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_REGISTER` | `bool` | `playground-login-blade.routes.register` |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_RESET`    | `bool` | `playground-login-blade.routes.reset`    |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_TOKEN`    | `bool` | `playground-login-blade.routes.token`    |
| `PLAYGROUND_LOGIN_BLADE_ROUTES_VERIFY`   | `bool` | `playground-login-blade.routes.verify`   |

## Sessions

By default, authentication tokens will be saved in the session. Sessions use the Laravel `web` middleware.

| env()                            | type   | config()                                |
|----------------------------------|--------|-----------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_SESSION` | `bool` | `playground-login-blade.routes.session` |

## Sitemap

This package provides support for displaying a website map with the [Playground Site Blade](https://github.com/gammamatrix/playground-site-blade) package.

| env()                                   | type     | config()                               |
|-----------------------------------------|----------|----------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_SITEMAP_ENABLE` | `bool`   | `playground-login-blade.sitemap.enable`|
| `PLAYGROUND_LOGIN_BLADE_SITEMAP_GUEST`  | `bool`   | `playground-login-blade.sitemap.guest` |
| `PLAYGROUND_LOGIN_BLADE_SITEMAP_USER`   | `bool`   | `playground-login-blade.sitemap.user`  |
| `PLAYGROUND_LOGIN_BLADE_SITEMAP_VIEW`   | `string` | `playground-login-blade.sitemap.view`  |

## UI

If `PLAYGROUND_LOGIN_BLADE_LAYOUT` is not set, it defaults to `PLAYGROUND_BLADE_LAYOUT` from the base [Playground Blade](https://github.com/gammamatrix/playground-blade) package.

| env()                           | type     | config()                        |
|---------------------------------|----------|---------------------------------|
| `PLAYGROUND_LOGIN_BLADE_LAYOUT` | `string` | `playground-login-blade.layout` |
| `PLAYGROUND_LOGIN_BLADE_VIEW`   | `string` | `playground-login-blade.view`   |

