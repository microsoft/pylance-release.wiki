Suggested fixes to common problems, garnered from the issues.

## Packages are not found when using editable installs

`setuptools` recently added support for [PEP 660](https://peps.python.org/pep-0660), which breaks a lot of tools that do static analysis, including `pyright` and `pylance`. The `setuptools` docs have instructions on how, for the time being, you can [replicate the legacy behavior](https://setuptools.pypa.io/en/latest/userguide/development_mode.html#legacy-behavior). Using [strict mode](https://setuptools.pypa.io/en/latest/userguide/development_mode.html#strict-editable-installs) is another option.

