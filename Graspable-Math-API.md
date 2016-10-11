## Embedding a Graspable Math Canvas

In order to include the GM canvas into a web page, include a script tag to load the `gm-inject.js` script. Then call the `loadGM` method to load all GM scripts and css files when you want to use GM on the page. Pass a callback to `loadGM` get notified when everything is ready. At that point, you can insert a GM canvas into the page using `gmath.insertCanvas()`.

Minimal example:

```html
<!doctype html>
<meta charset="utf-8">
<title>GM Canvas Example</title>
<script src="https://graspablemath.com/shared/libs/gmath/gm-inject.js"></script>

<body>
<div id='gm-div' style="margin: 20px; height: 400px"></div>
<script>
loadGM(initCanvas, { version: '0.12.0' });

function initCanvas() {
  console.log('using gmath version', gmath.version);
  canvas = gmath.insertCanvas('#gm-div');
  canvas.model.createElement('derivation', { eq: '2x-1=3', pos: { x: 'center', y: 50 } });
}
</script>
```

## Loading and Saving a Canvas State

Use the methods `canvas.saveToJSON()` and `canvas.loadFromJSON()` to save and load canvas states.

## Creating Derivations

To create a derivation on an existing canvas, use the `canvas.model.createElement()` method. This method takes up to four arguments. See the code example above.

* `type`... must be "derivation"
* `options`... an js object specifying settings like the position and initial equation
* `method`... optional, a string that is recorded during logging
* `callback`... optional, a method that is called after the derivation is initialized and displayed, the derivation is passed as the first argument


## Listening to Events

### Creation and Deletion of Derivations

Unless disabled, the user can create new derivations and remove existing ones on the canvas. To listen to create events, use `canvas.model.on('create', callback)` and `canvas.model.on('remove', callback)`. The first argument to the callback function will be an event object with these fields:

* `type`... can be 'create' or 'remove'
* `target`... a reference to the canvas element (use `target.type` to check what kind of element it is)

### Changes in the State of a Derivation

In order to react to the mathematical state of derivations on a canvas, you can listen to change events on a derivation. If `dl` is a derivation object, use `dl.events.on('change', callback)`. The callback method will be called with an event object with these fields:

* ``
* ``



