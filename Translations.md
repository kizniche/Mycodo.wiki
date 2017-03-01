To create your own translation, use the following commands.

```cd ~/Mycodo/mycodo```

Create a messages.pot file from searching all files that contain translatable text.

```pybabel extract -F babel.cfg -k lazy_gettext -o messages.pot .```

Create the translation for the new language (in this case it is 'es' for Spanish).

```pybabel init -i messages.pot -d mycodo_flask/translations -l es```

There will now be the file 'messages.po' created in ~/Mycodo/mycodo/mycodo_flask/translations/es/LC_MESSAGES/

Edit messages.po (I used [poedit](https://poedit.net/)) to edit and save the translation for each translatable word or phrase.

Finally, compile the new translation.

```pybabel compile -d mycodo_flask/translations```

If you would like to rescan for translatable text and update your language's messages.po file (or add translations to an already-created messages.po) without losing your previous translation work, use the following commands instead of the above commands. Then edit with poedit (or similar app) and compile for it to take effect.

```
pybabel extract -F babel.cfg -k lazy_gettext -o messages.pot .
pybabel update --ignore-obsolete -i messages.pot -d mycodo_flask/translations
pybabel compile -d mycodo_flask/translations
```

The important file is ~/Mycodo/mycodo/mycodo_flask/translations/##/LC_MESSAGES/messages.po (with '##' representing the language code, e.g. 'es' for spanish, 'fr' for French) that should either be sent to me or added to a pull request. This is how the new translations can be incorporated into Mycodo.

Refer to [The Flask Mega-Tutorial, Part XIV: I18n and L10n](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-xiv-i18n-and-l10n) for more details of this process.