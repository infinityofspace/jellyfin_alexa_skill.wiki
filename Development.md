If you would like to participate in the development of the skill, you will find important information below.

## Translations

If you want texts that will be presented to the user, then add the decorator `@translate` to the handler function. This adds to the function a `GNUTranslations` object parameter named `translations`. In the function you can then internationalize texts with `translation.gettext("my text")`. Each text modification must go through the following 2 steps for internationalization update.

### Extraction of new translatable strings

Go to the root directory of your local repo copy and extract the strings with the following command:
```commandline
python3 setup.py extract_messages
```

### Update the language specific po files

Go to the root directory of your local repo copy and update the language specific po files with the following command:
```commandline
python3 setup.py update_catalog
```

### Compile mo files

This step is performed automatically when installing the package or building the package and does not need to be done manually. For this reason you should not commit the compiled mo files to the repo.

For the development, however, the translations must be compiled. This can be done with the following command in the root directory of your local repo copy:
```commandline
python3 setup.py compile_catalog
```
