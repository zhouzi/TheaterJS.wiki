When making a mistake, a random character near the mistyped one is used instead.
Assuming you are using a `qwerty` keyboard, mistyping a `q` would result in a `a`, `s` or `w`.
If the mistyped character is not mapped in TheaterJS (e.g. `%`), it'll use a random one.

By default, TheaterJS locale configuration is set to "detect" which mean it'll try to get user's language.
If there's no support for user's language, it will fallback to "en".
If you do not want to use the detect feature, have a look at the [Instantiation & Configuration](https://github.com/Zhouzi/TheaterJS/wiki/Instantiation-&-Configuration) page.

## Example

For example, if you want to use the russian locale, make sure to include the `theater.run.js` or `theater.ru.min.js` file.

```html
<script src="path/to/theater.js"></script>
<script src="path/to/theater.ru.js"></script>
<script>var theater = new TheaterJS({ locale: "ru" });</script>
```

--

Available locales can be found in the [`/build/locales`](https://github.com/Zhouzi/TheaterJS/tree/gh-pages/build/locales) folder.
If you are interested in adding support for another language, have a look at [CONTRIBUTING.md](https://github.com/Zhouzi/TheaterJS/blob/gh-pages/CONTRIBUTING.md).