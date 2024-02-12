## Loading

| env()                                | type   | config()                             |
|--------------------------------------|--------|--------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_LOAD_VIEWS`  | `bool` | `playground-login-blade.load.views`  |
| `PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` | `bool` | `playground-login-blade.load.routes` |

`PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` must be enabled to load the routes in the application (unless published to your app - the control for this is in the [ServiceProvider.php](https://github.com/gammamatrix/playground-login-blade/blob/develop/src/ServiceProvider.php))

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
