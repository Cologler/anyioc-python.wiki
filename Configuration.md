anyioc allows you to load config from a `dict` object.

To prevent adding dependencies (like `pyyaml`), you should load the config by yourself and pass it to anyioc.

``` py
conf = ... # load by yourself

from anyioc import ServiceProvider
from anyioc.utils_conf import BadConfError, load_conf

provider = ServiceProvider()
load_conf(provider, conf)
# now the provider is configured.
```

If a `BadConfError` is raised, it should contain a useful message that can help you fix the config problems.

## Configuration Format

*list-style allow you map single key to many services.*

### Register Services

``` py
provider.register_singleton('key_1', lambda ioc: 'value_1')
```

are equals dict style:

``` py
load_conf(provider, {
    'services': {
        'key_1': {
            'factory': lambda ioc: 'value_1',
            'lifetime': 'singleton',
        },
        # more ...
    }
})
```

or list style:

``` py
load_conf(provider, {
    'services': [
        {
            'key': 'key_1',
            'factory': lambda ioc: 'value_1',
            'lifetime': 'singleton',
        },
        # more ...
    ]
})
```

#### Required Fields:

- factory - can be a string or a callable or a dict.
            if it is str, it should be a console_scripts like (`module-name:function-name`) string;
            if it is dict, it should contain `module` and `name` fields.
- key - only required on the list-style.

#### Optional Fields

- lifetime - can be a string or a `LifeTime`, default is `transient`.
- enter - a bool value to determine whether should call `provider.enter()`
- inject_by - can be a string or a dict. 
              if it is str, anyioc try to find the matched function from `anyioc.utils`;
              if it is dict, it should map the parameter name to the key of service.

### Register Values

``` py
provider.register_value('key_1', 'value_1')
```

are equals dict style:

``` py
load_conf(provider, {
    'values': {
        'key_1': 'value_1',
        # more ...
    }
})
```

or list style:

``` py
load_conf(provider, {
    'values': [
        { 'key: 'key_1', 'value': 'value_1'},
        # more ...
    ]
})
```

special field on list style:

- if the optional field `ref` is set `True`, that means the value should resolve on runtime like the factory of service.

for example:

``` py
load_conf(provider, {
    'values': [
        { 'key: 'key_1', 'ref': True, 'value': 'anyioc:ServiceProvider' }
    ]
})
assert provider['key_1'] is anyioc.ServiceProvider
```

### Register Binds

``` py
provider.register_bind('key_1', 'targetkey_1')
```

are equals dict style:

``` py
load_conf(provider, {
    'binds': {
        'key_1': 'targetkey_1',
        # more ...
    }
})
```

or list style:

``` py
load_conf(provider, {
    'binds': [
        { 'key: 'key_1', 'target': 'targetkey_1'},
        # more ...
    ]
})
```

### Register Groups

``` py
provider.register_group('key_1', ['sub_key_1', 'sub_key_2'])
```

are equals dict style:

``` py
load_conf(provider, {
    'groups': {
        'key_1': ['sub_key_1', 'sub_key_2'],
        # more ...
    }
})
```

or list style:

``` py
load_conf(provider, {
    'groups': [
        { 'key: 'key_1', 'keys': ['sub_key_1', 'sub_key_2']},
        # more ...
    ]
})
```
