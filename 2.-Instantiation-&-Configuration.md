# Instantiation

```javascript
    var theater = new TheaterJS();
```

# Configuration

name|default|description
----|-------|-----------
erase|`true`|Whether or not to play the erase animation before writing the next speech.
autoplay|`true`|If true, plays the scenario automatically. Otherwise, you'd have to call `theater.play()`
locale|`"detect"`|Customize keyboards, see [Keyboards & Localization](https://github.com/Zhouzi/TheaterJS/wiki/Keyboards-&-Localization).
minSpeed|50|Minimum delay between each characters (the lower, the faster)
maxSpeed|600|Maximum delay between each characters (the greater, the slower)

# Example

```javascript
    var theater = new TheaterJS({
        erase: true,
        autoplay: true,
        locale: "detect",
        minSpeed: 50,
        maxSpeed: 600
    });
```

Using a custom locale (see [Keyboards & Localization](https://github.com/Zhouzi/TheaterJS/wiki/Keyboards-&-Localization) for more informations).

```javascript
    var theater = new TheaterJS({ locale: "ru" });
```