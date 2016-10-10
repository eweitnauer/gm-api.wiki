# Embedding the Graspable Math Canvas in a web page

In order to include the GM canvas into a web page, include a script tag to load the `gm-inject.js` script. Then call the `loadGM` method to load all GM scripts and css files when you want to use GM on the page. Pass a callback to `loadGM` get notified when everything is ready. At that point, you can insert a GM canvas into the page using `gmath.ui.CanvasFactory`.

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
  canvas = new gmath.ui.CanvasFactory( '#gm-div');
  canvas.model.createDL({ eq: '2x-1=3', pos: { x: 'center', y: 50 } });
}
</script>
```