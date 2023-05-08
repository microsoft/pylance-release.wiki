Suggested fixes to common problems, garnered from the issues.

## Packages are not found when using editable installs

`setuptools` recently added support for [PEP 660](https://peps.python.org/pep-0660), which breaks a lot of tools that do static analysis, including `pyright` and `pylance`. The `setuptools` docs have instructions on how, for the time being, you can [replicate the legacy behavior](https://setuptools.pypa.io/en/latest/userguide/development_mode.html#legacy-behavior). Using [strict mode](https://setuptools.pypa.io/en/latest/userguide/development_mode.html#strict-editable-installs) is another option.


## Type "foo" cannot be assigned to type "bar"

Here's a bunch of example issues that might be similar to your bug (which may provide a resolution):

- ['None' is unexpected in type](https://github.com/microsoft/pylance-release/issues/4270)
- [Cannot assign literals to a TypeVar even when it's the same](https://github.com/microsoft/pylance-release/issues/4112)
- [Union of types cannot be assigned to a specific type](https://github.com/microsoft/pylance-release/issues/3865)
- [Union cannot be used in a list](https://github.com/microsoft/pylance-release/issues/3624)
- [Unpack operator doesn't find the correct type](https://github.com/microsoft/pylance-release/issues/3598)
- [Variable cannot be used as a type](https://github.com/microsoft/pylance-release/issues/3155)

`Pyright` also has [documentation](https://github.com/microsoft/pyright/blob/main/docs/type-concepts.md#type-assignability) on this specific error that might help.