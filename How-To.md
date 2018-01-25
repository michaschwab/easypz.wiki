# Loading EasyPZ
To load EasyPZ, you can either use the npm package easypz (`npm i easypz`), or you can use the online version:

```html
<script src="https://code.easypz.io/easypz.latest.js"></script>
```

# Enabling Easypz
To use EasyPZ, it needs to be bound to an element, usually a SVG element. This can be either done in HTML:

```html
<svg width="600" height="400" easypz>
```

Or via JavaScript:

```javascript
new EasyPZ(document.getElementsByClassName('svg')[0], function() {});
```


Then, EasyPZ will detect when a user wants to pan and zoom. The three ways this information can be used to update the visualization are discussed in the settings.

# EasyPZ Settings

## Updating the Visualization

There are three ways that panning and zooming can be applied to update your visualization:

1. Automatically applying the transformation to the svg (easiest)
2. Implementing an "onTransformed" Method (good for most advanced cases)
3. Implementing "onPanned", "onZoomed", and "onResetAbsoluteScale" methods (advanced cases, rarely needed).

### Automatic Transformation
This is the method used at http://demos.easypz.io/ and for examples such as [this one](https://jsfiddle.net/michaschwab/6npan023/3/). This method only works when EasyPZ is bound to an element via HTML. You can specify which elements the transformation applies to:

```html
<svg easypz='{"applyTransformTo": "svg > *"}' width="400" height="400">
```

Here, the transformation is applied to all top level elements of the SVG. Nested elements do not need the transformation, since transformations on a SVG element are applied to its child elements. The selector can be easily changed however, for example to keep legends static.

### Implementation using onTransformed
The zooming and panning can not always occur as SVG transformation, and may require changes in SVG paths, or could be used for other visualizations altogether, such as canvas and WebGL. For those cases, EasyPZ will still compute the total translate and scale required, and hand over the task of applying this knowledge to the developer. Examples are [this force layout](https://bl.ocks.org/michaschwab/d1f00f040ba726785b03ac9477b4711f) and [this canvas-based example](https://jsfiddle.net/michaschwab/wpkLjrfh/4/).

This method can be used both with the HTML and the JS-based instantiation of EasyPZ. The two examples above use the JS based version:

```javascript
new EasyPZ(document.getElementsByClassName('svg')[0], function(transform)
{
    // Use transform.scale, transform.translateX, transform.translateY to update your visualization
});
```

To use the HTML version, the simplest way is to create a function with name "applyTransformTo". EasyPZ will automatically call it. If you prefer a different function name, you can pass it to EasyPZ with a different instantiation:

```html
<svg width="600" height="400" easypz='{"onTransformed": "nameOfYourTransformFunction"}'>
```

You can then implement your function as follows:

```javascript
function nameOfYourTransformFunction(transform)
{
    // Use transform.scale, transform.translateX, transform.translateY to update your visualization
}
```

## Modes

## Scale and Translate Bounds

# Extending EasyPZ