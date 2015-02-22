# Summary

* [describe](#describe)

---

# `describe`

In TheaterJS, you can `describe` multiple actors, each one having its own traits and "voice".

```javascript
    theater.describe(/* actor's name */, /* actor's traits */, /* actor's voice */);
```

## Traits

name|default|description
----|-------|-----------
experience|`.6`|A number between 0 and 1, defines an actor's overall experience.
speed|*`experience`*|A number between 0 and 1, defines how fast an actor *type*.
accuracy|*`experience`*|A number between 0 and 1, defines how often an actor makes mistakes.
invincibility|*`experience * 10`*|Number, when an actor makes a mistakes and fix it, he'll be "invincible" for the next x characters. Meaning he can't make mistakes during this period.

**Example**

```javascript
    // If the second parameter of `describe` is not an object,
    // it will be considered as the actor's experience and be used as the default for the other traits.
    theater.describe("Vader", .6, /* actor's voice */);

    theater.describe("Luke", {
        experience: .6,
        speed: .8,
        accuracy: .4,
        invincibility: 20
    }, /* actor's voice */);
```

## Voice

An actor's voice is a function used to display its speech. The function passed will receive 4 arguments:

name|description
----|-----------
newValue|The new value.
newChar|The new character (might be null).
prevChar|The previous characters (might be null).
speech|The whole speech.

**Example**

```javascript
    theater.describe("Vader", .8, function (newValue) {
        console.log(newValue);
    });

    theater.describe("Luke", .8, function (newValue) {
        document.title = newValue;
    });
```

It also means that it should works properly no matter your environment.
Have a look at this AngularJS example:

```javascript
    angular
        .module("app", [])
        .controller("DemoController", [
            "$scope",
            function ($scope) {
                $scope.vader = "";

                var theater = new TheaterJS();
                theater.describe("Vader", .8, function (newValue) {
                    $scope.$apply(function () {
                        $scope.vader = newValue;
                    });
                });
            }
        ]);
```

**Note:** Chances are you will use TheaterJS to deal with html elements so to make it easier, the third argument passed to `describe` can be a selector string.

```javascript
    theater.describe("Vader", .8, "#vader");
```

---

# `write`

TODO

---

# `play`

TODO

---

# `stop`

TODO

---

# Events

TODO

## `on`

TODO

## `emit`

TODO