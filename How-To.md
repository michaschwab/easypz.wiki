# Loading EasyPZ
To load EasyPZ, you can either use the npm package easypz (`npm i easypz`), or you can use the online version:

`<script src="https://code.easypz.io/easypz.latest.js"></script>`

# Enabling Easypz
To use EasyPZ, it needs to be bound to an element, usually a SVG element. This can be either done in HTML:

`<svg width="600" height="400" easypz>`

Or via JavaScript:

`new EasyPZ(document.getElementsByClassName('svg')[0], function() {});`


Then, EasyPZ will detect when a user wants to pan and zoom. The three ways this information can be used to update the visualization are discussed in the settings.

# EasyPZ Settings

## Updating the Visualization

There are three ways that panning and zooming can be applied to update your visualization:

1. Automatically applying the transformation to the svg (easiest)
2. Implementing an "onTransformed" Method (good for most advanced cases)
3. Implementing "onPanned", "onZoomed", and "onResetAbsoluteScale" methods (advanced cases, rarely needed).

### Automatic Transformation
This is the method used at http://demos.easypz.io/ and for examples such as [this one](https://jsfiddle.net/michaschwab/6npan023/3/).

### Implementation using 

# Settings

## Modes


# Manual Implementation

# Extending EasyPZ