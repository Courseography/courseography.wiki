## The JSdoc
Every function must have a JSdoc. JSdocs sit atop the function declaration, and look like this:

```javascript
/**
 * Constructs an Edge.
 * @param {Node} parent This Edge's source Node.
 * @param {Node} child This Edge's child Node.
 * @param {string} name The id of the SVG path element that this Edge represents.
 * @constructor
 */
function Edge(parent, child, name) {
    'use strict';

    this.parent = parent;
    this.child = child;
    this.name = name;
    this.status = 'inactive';
}
```
### Passive Voice
JSdoc descriptions must be written in the passive voice, e.g `Constructs an Edge.`. 
* Every global variable must have a description