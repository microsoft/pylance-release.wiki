Suggested fixes to common problems, garnered from the issues.

## Packages are not found when using editable installs

`setuptools` recently added support for PEP660, which breaks a lot of tools that do static analysis, including `pyright` and `pylance`. You can force the old behavior of setuptools by setting the environment variable `SETUPTOOLS_ENABLE_FEATURES="legacy-editable"`.


