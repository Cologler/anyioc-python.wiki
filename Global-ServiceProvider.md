By default, you should create your own `ServiceProvider`.

However, anyioc still provides some scoped `ServiceProvider` to help your life easier.

# Process Scoped

anyioc provide a singleton global `ServiceProvider` to share services in the python process.

``` py
from anyioc.g import ioc

# ioc just a global `ServiceProvider` instance
```

`anyioc.g.ioc` is helpful if you writing a final application instead of a library or package.

# Module Scoped and Namespace Scoped

anyioc also provides module scoped `ServiceProvider` and namespace scoped `ServiceProvider`:

- `anyioc.g.get_module_provider(name=None)`
- `anyioc.g.get_namespace_provider(name=None)`

If the `name` param is not provided, `get_*_provider` will detect the module name from the caller function.

The difference between each is `get_namespace_provider` will split the module name by `.` and take the first part, that means:

``` py
get_module_provider('a') is get_namespace_provider('a.b.c')
```

## Auto init for `get_*_provider`

When you call `get_module_provider('a.b')` first time, 
it will auto try to find `a.b.init_ioc` module if exists, 
and run `a.b.init_ioc.conf_ioc(service_provider)` if `conf_ioc` is callable.
