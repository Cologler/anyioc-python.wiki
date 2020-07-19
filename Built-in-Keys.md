anyioc contains some built-in keys to help your life easier:

type    | value                           | description
:-------|:--------------------------------|:-----------------------------------
str     | ioc                             | current `ServiceProvider` instance.
str     | provider                        | current `ServiceProvider` instance.
str     | service_provider                | current `ServiceProvider` instance.
type    | anyioc.ServiceProvider          | current `ServiceProvider` instance.
type    | anyioc.IServiceProvider         | current `ServiceProvider` instance.
_Symbol | anyioc.Symbols.provider         | current `ServiceProvider` instance.
_Symbol | anyioc.Symbols.provider_parent  | parent `ServiceProvider` instance.
_Symbol | anyioc.Symbols.provider_root    | root `ServiceProvider` instance.
_Symbol | anyioc.Symbols.cache            | scoped service cache dict.
_Symbol | anyioc.Symbols.missing_resolver | the missing resolver.
_Symbol | anyioc.Symbols.caller_frame     | frame info of caller.

**NOTE: overwrite `_Symbol` type keys may break the expected behavior, don't do that until you know what you doing.**