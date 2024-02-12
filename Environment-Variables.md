## Loading

| env()                                | type   | config()                             |
|--------------------------------------|--------|--------------------------------------|
| `PLAYGROUND_LOGIN_BLADE_LOAD_VIEWS`  | `bool` | `playground-login-blade.load.views`  |
| `PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` | `bool` | `playground-login-blade.load.routes` |

`PLAYGROUND_LOGIN_BLADE_LOAD_ROUTES` must be enabled to load the routes in the application (unless published to your app - the control for this is in the [ServiceProvider.php](https://github.com/gammamatrix/playground-login-blade/blob/develop/src/ServiceProvider.php))
