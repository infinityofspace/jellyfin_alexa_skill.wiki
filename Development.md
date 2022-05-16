If you would like to participate in the development of the skill, you will find important information below.

## Notice

If you also test your skill (for code changes or translations) you should consider setting the `force_reset_skill` attribute in the `skill.conf` to `true`. This ensures that all previous customization whether automatic or in the Alexa Web Console, are overwritten with the current local skill models and manifest. However, this significantly increases the startup time of the skill, since the skill models for the various supported languages must first be created in the cloud, which can take several seconds.

## Add translation for a new locale

If you want to add a new locale, you can do so by following the steps below:

1. Create a new folder path according to the schema `<local-iso>/LC_MESSAGES` in the existing folder `jellyfin_alexa_skill/locales`
2. Copy the existing english `skill.po` [file](https://github.com/infinityofspace/jellyfin_alexa_skill/blob/main/jellyfin_alexa_skill/locales/en/LC_MESSAGES/skill.po) in your newly created `LC_MESSAGES` folder from step 1.
3. Now you can start with the actual translation. You only have to add the translations in the string of `msgstr`, the text to be translated is in the `msgid`. You have to make sure that the original text of `msgid` remains unchanged, because this is needed for the assignment of the translation. Some texts contain certain tokens which must not be changed because they are used for inserting dynamic content (for example `{title}` or `{by_artist}`) or for pauses in speech (for example `<break/>`).
4. When you are done with the translation, you can now create a Pull Request with your new locale.

## Translations during development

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