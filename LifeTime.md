## Scope ServiceProvider

You should use `ServiceProvider.scope()` to create sub scoped `ServiceProvider`.

``` py
with service_provider.scope() as scoped_provider:
    with scoped_provider.scope() as scoped_scoped_provider:
        with scoped_scoped_provider.scope() as scoped_scoped_scoped_provider:
            ...
```

## LifeTime enum

There are three kinds of `LifeTime`.

- transient - always create a new instance.
- scoped - singleton for per ServiceProvider instance. 
- singleton - always singleton for the ServiceProvider which registered on and all sub scoped `ServiceProvider`. *always thread-safe*.

*For value service (registered with `ServiceProvider.register_value()`), always singleton.*

## Visibility

- The service which registered on a scoped `ServiceProvider`, only the scoped `ServiceProvider` and sub scoped `ServiceProvider` create from it can visit.

## `__enter__` and `__exit__`

- `ServiceProvider` implemented `__enter__` and `__exit__`.
- when calling `ServiceProvider.__exit__`, `ServiceProvider` will call `__exit__` on all watched services.
- `ServiceProvider` will watch the sub scoped `ServiceProvider` which created from it.
- `ServiceProvider` won't auto watch any other service until you manually call `ServiceProvider.enter(service)`.