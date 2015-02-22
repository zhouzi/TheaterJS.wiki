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

This method is used to add scenes to the scenario. `write` actually accepts an indefinite number of arguments of different types. Below is an example of the 6 different possibilities.

```javascript
theater
    .write("Vader:Luke.")
    .write("I am your father.")
    .write(-1)
    .write(600)
    .write(function () { /* do something */ })
    .write({ name: "say", args: ["Believe me!"] });
```

### `"Vader:Luke."` Set actor then type a speech

```javascript
theater.write("Vader:Luke");
```

Here the argument passed to the `write` method is a string prefixed by an actor's name.
It actually adds three scenes to the scenario:

scene name|description
----------|-----------
`actor`|Update the typing actor.
`erase`|Erase current actor's previous speech.
`say`|Type a speech.

### `"I am your father."` Append speech value

```javascript
theater.write("I am your father.");
```

The string is not prefixed by an actor's name and creates only one scene:

scene name|description
----------|-----------
`say`|Type the speech.

It means that instead of replacing the current actor's speech value, it will append it.

### `-1` Erase x characters

```javascript
theater.write(-1);
```

When passing a negative number to the `write` method, it will erase the `x` last characters of the current speech value.

### `600` Wait

```javascript
theater.write(600);
```

Positive numbers create a `wait` scene which makes a break/pause lasting for the amount of the argument (ms).

### `function () { /* do something */ }` Callback

```javascript
theater.write(function () { /* do something */ });
```

Passing a function to `write` creates a `call` scene which calls the function when the scene is played.
The function's context (`this`) is set to the current TheaterJS instance.

#### Asynchronous callback

Sometimes, you might want to use an asynchronous callback.
In this case you'll have to build a "scene object" (see below) and pass `true` as the second argument.

```javascript
theater.write({ name: "call", args: [function () { /* do something */ }, true] });
```

When this scene is played, the execution of the scenario will be "paused".
To play the next scene and continue the scenario, you will need to call `this.next()`.

```javascript
theater.write({
    name: "call",
    args: [
        function () {
            var self = this;
            
            setTimeout(function () {
                self.next();
            }, 1000);
        },
        true
    ]
});
```

### `{ name: "say", args: ["Believe me!"] }` Scene object

The previous snippets are actually just shorthands.
The arguments are "parsed" and transformed into scene objects.

```javascript
theater
    .write("Vader:Luke.")
    .write("I am your father.")
    .write(-1)
    .write(600)
    .write(function () { /* do something */ })
    .write({ name: "say", args: ["Believe me!"] });
```

Is exactly the same as:

```javascript
theater
    .write({ name: "actor", args: ["Vader"] })
    .write({ name: "erase", args: [] })
    .write({ name: "say", args: ["Luke"] })
    .write({ name: "say", args: ["I am your father"] })
    .write({ name: "erase", args: [-1] })
    .write({ name: "wait", args: [600] })
    .write({ name: "call", args: [function () { /* do something */ }] })
    .write({ name: "say", args: ["Believe me!"] });
```

A scene object has two keys:

* `name` (string): the scene's name is used to call the appropriate method when the scene is played.
* `args` (array): an array of arguments passed to the method.

---

# `play`

```javascript
theater.play();
```

Play the scenario from where it left. To restart from scratch, pass `true`:

```javascript
theater.play(true);
```
**Example**

```javascript
theater
    .write("Vader:Luke.", 600)
    .write("I am your father")
    .write(function () {
        // loop on the scenario
        this.play(true);
    });
```

---

# `stop`

```javascript
theater.stop();
```

The stop method will let the current scene ends before stopping the scenario. To resume, call `theater.play()`.

---

# Events

TheaterJS has a built-in event handler.

## `on`

```javascript
theater
    .on("say:start", function (event, args...) {
        console.log("a say scene started");
    })
    .on("say:end", function (event, args...) {
        console.log("a say scene ended");
    });
```

The value before the `:` is the event's scope while the other part of the string is the event itself.
To add a listener on several events, just separate them by a comma:

```javascript
theater
    .on("say:start, erase:start", function (event) {
        // add blinking caret
    })
    .on("say:end, erase:end", function () {
        // remove blinking caret
    });
```

**Note:** use `theater.on("*", function (event, realEvent, args...) {});` if you want to listen to all events.

## `emit`

```javascript
theater
    .emit("scope", "event", ["your", "arguments", "go", "here"])
    .emit("customEvent", ["you", "might", "not", "need", "the", "event", "part"]);
```

The `emit` method accepts up to three arguments. The first being the "scope", the second the event and the third an array of arguments. If you don't need to specify an event, simply skip it.