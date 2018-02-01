d3.zoom is great. For many default purposes of visualization creators, it works just as well as EasyPZ:

Like EasyPZ, d3.zoom..
* Works for SVG or other languages such as canvas
* Has pinch to zoom (mobile)
* Tracks the total transformation
* Allows specification of zoom and pan bounds

However, it has some limitations:

* **Very limited set of interactions** (double click zoom in, wheel zoom, 1:1 pan, pinch zoom). EasyPZ has over 20 ways of panning and zooming.
* **No control over the zoom method settings** (exception: the wheel speed can be defined). In EasyPZ, every single setting of every single way of panning and zooming can be overridden.
* **Not Extendable**. In EasyPZ, anyone can add their pan and zoom methods, and add a custom solution for their visualization, or use it to compare the interactions.
* **No automatic mode**. The SVG transform has to be set manually, slightly raising the bar for beginners.
* It does not keep track of existing transformation like translate (e.g. if elements are already being "translated", e.g. in a tree map)
* No browser bookmark that previews the interaction
