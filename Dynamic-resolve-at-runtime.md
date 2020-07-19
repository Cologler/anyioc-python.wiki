anyioc support dynamic resolve a service without register, you can do that by using `IServiceInfoResolver`.

Here is an example of dynamic load module by module name:

``` py
from anyioc import ServiceProvider
from anyioc.symbols import Symbols
from anyioc.ioc_resolver import ImportServiceInfoResolver

import sys
provider = ServiceProvider()
resolver = ImportServiceInfoResolver().cache() # use `.cache()` can cache the results and prevent resolve again.
provider[Symbols.missing_resolver].append(resolver) # append to the next layer
assert sys is provider['sys']
```

When a key was unable to resolve, `ServiceProvider` will try to create an `IServiceInfo` from `IServiceInfoResolver`, then use the `IServiceInfo` to resolve the service.

anyioc include some built-in missing resolvers:

- `ImportServiceInfoResolver`   - import module by name from a `str` key
- `TypesServiceInfoResolver`    - create instance by type from a `type` key
- `TypeNameServiceInfoResolver` - create instance by type name from a `str` key
- `TypingServiceInfoResolver`   - get services tuple by keys from a `typing.Tuple` key.

Let see they definitions:

``` py
class IServiceInfoResolver:
    def get(self, provider, key) -> IServiceInfo: # get the `IServiceInfo`.
        ...

class IServiceInfo:
    def get(self, provider) -> object:  # get the value.
        ...
```

You can create your own `IServiceInfoResolver` class by inherit `IServiceInfoResolver`.