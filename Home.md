# Deprecated, see the [README.md](https://github.com/Zhouzi/TheaterJS/blob/master/README.md) for documentation as of v2

**TheaterJS** is a typing effect mimicking human behavior.

* Everything you need to know is demonstrated and explained in this [codepen](http://codepen.io/Zhouzi/pen/JoRazP?editors=001).
* The demo is also available on the [TheaterJS page](http://gabinaureche.com/TheaterJS).

Feel free to submit any [suggestions/issues](https://github.com/Zhouzi/TheaterJS/issues) and [contribute](https://github.com/Zhouzi/TheaterJS/blob/gh-pages/CONTRIBUTING.md) to TheaterJS.

**Note:** Please make sure you are not confusing this project with [TheatreJS](http://theatrejs.org/).

# Usage

Include the `theater.js` or `theater.min.js` file by wether:

* Downloading the files in the `/build` folder of this repository
* Using `bower install theaterjs`
* Using jsDeliver CDN: `//cdn.jsdelivr.net/theaterjs/latest/theater.min.js`

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Basic Example</title>
    </head>
    
    <body>
        <div id="vader"></div>
        <div id="luke"></div>
        
        <script src="path/to/theater.js"></script>
        <script>
            // Instantiation
            var theater = new TheaterJS();
            
            // Describe actors
            theater
                .describe("Vader", .8, "#vader")
                .describe("Luke", .6, "#luke");
            
            // Write the scenario
            theater
                .write("Vader:Luke.", 600)
                .write("Luke:What?", 400)
                .write("Vader:I am...", 400, " your father.");
            
            // Listen to theater's events
            theater
                .on("say:start, erase:start", function () {
                    // add blinking caret
                })
                .on("say:end, erase:end", function () {
                    // remove blinking caret
                })
                .on("*", function () {
                    // do something
                });
        </script>
    </body>
</html>
```

# Features

* HTML support within the speeches
* Chainable methods
* Custom locale/keyboard
* Environment agnostic
* Multiple actors handling
* Easy scenario creation
* Events support