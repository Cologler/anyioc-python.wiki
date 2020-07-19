By default, the `factory` argument of `ServiceProvider.register*()` only accept a single parameter or none parameter callable.

anyioc provides some `inject_by_*` util function to help it easier, you can import them from `anyioc.utils`.

## inject_by_name

Inject arguments by parameter name.

``` py
@inject_by_name
def func(a, b='x'):
    return a + b
```

is equals:

``` py
def func(ioc):
    def _func(a, b):
        return a + b
    return _func(a=ioc['a'], b=ioc.get('b', 'x'))
```

## inject_by_anno

Inject arguments by parameter annotation.

``` py
@inject_by_anno
def func(a: int, b: str='x'):
    return a + b
```

is equals:

``` py
def func(ioc):
    def _func(a, b):
        return a + b
    return _func(a=ioc[int], b=ioc.get(str, 'x'))
```

## inject_by_keys

Inject arguments by key-value pairs.

``` py
@inject_by_keys(a='key1', b='key2')
def func(a, b):
    return a + b
```

is equals:

``` py
def func(ioc):
    def _func(a, b):
        return a + b
    return _func(a=ioc['key1'], b=ioc['key2'])
```