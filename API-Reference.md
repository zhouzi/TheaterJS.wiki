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

```javascript
theater
  .write("Vader:I am your father.")
  .write(" For real....")
  .write(-1)
  .write(600)
  .write(function () { /* do something */ });
```

This example showcase 5 of the 6 possible action.
Let's examine it.

**Note:** the `write` method accepts an indefinite number of arguments.

```javascript
theater
  .write("Vader:Hello!")
  .write("How are you doing?");
```

Is equivalent to:

```javascript
theater.write("Vader:Hello!", "How are you doing?");
```

### Set actor & speech

```javascript
theater.write("Vader:I am your father.");
```

The argument passed to the `write` method is a string prefixed by an actor's name.
It actually adds three scenes:

scene name|description
----------|-----------
`actor`|Set the current speaking actor to the passed one.
`erase`|Erase the current speech value.
`say`|Type the speech.

What if you don't set a new speech to replace the current one but want to append a speech instead?

### Append speech value

```javascript
theater.write(" For real...");
```

Here the string is not prefixed by an actor's name and creates only one scene:

scene name|description
----------|-----------
`say`|Type the speech.

### HTML support

As of TheaterJS 1.2, HTML is supported in the speeches.

```javascript
theater.write('Vader:<a href="http://google.com?q=feelings">Search</a> your feelings...');
```

Have a look at this [fiddle](http://jsfiddle.net/6y5uqydw/).

### Erase x characters

```javascript
theater.write(-1);
```

When passing a negative number to the `write` method, it will erase x characters of the current speech value.
In this example, it would erase `1` character and Vader's speech would become "For real..." instead of "For real....".

### Wait

```javascript
theater.write(600);
```

Positive numbers create a `wait` scene which makes a break/pause lasting for the amount of the argument (ms).

### Callback

```javascript
theater.write(function () { /* do something */ });
```

Passing a function to `write` creates a `call` scene which calls the function when the scene is played.
Remember, the context is set to the current TheaterJS instance.

### Scene object

In fact, the previous snippets are just shorthands.
The arguments are "parsed" and transformed into scene objects.

```javascript
theater
  .write("Vader:I am your father.")
  .write(" For real....")
  .write(-1)
  .write(600)
  .write(function () { /* do something */ });
```

Is exactly the same as:

```javascript
theater
  .write({ name: "actor", args: ["Vader"] })
  .write({ name: "erase", args: [] })
  .write({ name: "say", args: ["I am your father."] })
  .write({ name: "say", args: [" For real...."] })
  .write({ name: "erase", args: [-1] })
  .write({ name: "wait", args: [600] })
  .write({ name: "call", args: [function () { /* do something */ }] });
```

The scene object has two keys:

* `name` (string): the scene's name is used to call the appropriate method when the scene is played.
* `args` (array): an array of arguments passed to the method.

Using the shorthands are clearly funnier but also limiting.
For example, what if your callback does some asynchronous task?

### Asynchronous callback

Let's say you want to make the screen blink for 2 seconds before calling the next scene.
In this case you'll have to pass `true` as a second argument to the `call` scene.

```javascript
theater.write({ name: "call", args: [blink, true] });
```

When this scene is played, the execution of the scenario will be "paused".
To play the next scene and continue the scenario, you will need to call `this.next()`.

```javascript
function blink () {
  var self = this; // current TheaterJS instance
  
  setTimeout(function () {
    // do something
    return self.next();
  }, 2000);
}
```

---

# `play`

TODO

---

# `stop`

TODO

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

The value before the `:` is the event's scope while the other part the string is the event itself.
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
  .emit("customEvent", ["you might not need the event part"]);
```

The `emit` method accepts up to three arguments. The first being the "scope", the second the event and the third the arguments. If you don't need to specify an event, simply skip it.