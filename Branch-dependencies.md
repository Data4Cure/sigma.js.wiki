For all branches with the exception of:
```
master -> curved-webgl-edges -> zoom-independent
master -> curved-arrow-mouse-bugfix -> zoom-independent
master -> svg-edge-arrow -> zoom-independent
```
I'm doing the following merges:
```
master -> some-branch -> d4c
```
Then d4c is used to compile the final version of the library.

Webgl curvedArrow is in zoom-independent (instead of curved-webgl-edges) because it needs 'edgesUsed', 'graph' and 'options' parameters passed to render. This is implemented in zoom-independent.

Arbitrary edge.control_point modification is implemented in curve-webgl-edges, but used in zoom-independent.
