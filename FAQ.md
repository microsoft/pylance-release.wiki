Suggested fixes to common problems, garnered from the issues.

## Packages are not found when using editable installs

If you want to use static analysis tools with an editable install, you should configure the editable install to use `.pth` files that contain file paths rather than executable lines (prefixed with `import`) that install import hooks.

For more details, see [Pyright's editable install documentation](https://microsoft.github.io/pyright/#/import-resolution?id=editable-installs).

## Type "foo" cannot be assigned to type "bar"

Here's a bunch of example issues that might be similar to your bug (which may provide a resolution):

- ['None' is unexpected in type](https://github.com/microsoft/pylance-release/issues/4270)
- [Cannot assign literals to a TypeVar even when it's the same](https://github.com/microsoft/pylance-release/issues/4112)
- [Union of types cannot be assigned to a specific type](https://github.com/microsoft/pylance-release/issues/3865)
- [Union cannot be used in a list](https://github.com/microsoft/pylance-release/issues/3624)
- [Unpack operator doesn't find the correct type](https://github.com/microsoft/pylance-release/issues/3598)
- [Variable cannot be used as a type](https://github.com/microsoft/pylance-release/issues/3155)

`Pyright` also has [documentation](https://github.com/microsoft/pyright/blob/main/docs/type-concepts.md#type-assignability) on this specific error that might help.

## How to switch Pylance builds
The first step in switching Pylance builds, regardless of which build you want, is to select Pylance in VS Code's Extensions pane:

![image](https://github.com/microsoft/pylance-release/assets/12820898/f06edcc1-0ea3-4ffd-b710-14c703dc12ac)

This will show a tab containing details on the version that is currently installed:
![image](https://github.com/microsoft/pylance-release/assets/12820898/fd20aa61-f15b-4ddc-8d4b-2fb7ffbb87b1)

### Switch from Release to Prerelease
To switch from Release to Prerelease, click the "Switch to Pre-Release Version" button:
![image](https://github.com/microsoft/pylance-release/assets/12820898/d19dcc63-a6d2-4f48-afd4-b1c4d77d80a6)

### Switch from Prerelease to Release
Similarly, to switch from Prerelease to Release, click the "Switch to Release Version" button:
![image](https://github.com/microsoft/pylance-release/assets/12820898/0a24f3db-8d7f-4b24-ae1f-b9d0c02f9e5c)

### Switch to a particular build
And to switch to a particular version (ex. to roll back to an earlier version), expand the "Uninstall" combo box and select "Install Another Version...". You will be presented with a list of Pylance versions to choose from:
![image](https://github.com/microsoft/pylance-release/assets/12820898/72d1fdfc-8498-4dc7-8c02-9c563850dd2b)