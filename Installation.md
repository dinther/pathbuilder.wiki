Pathbuilder comes as a single .scad file with no dependencies whatsoever. Therefore you can simply download pathbuilder.scad and drop it into your project folder or in your openSCAD library folder.

Then add 
```
include <pathbuilder.scad>
```
to the top of your source file and pathbuilder is ready to be used.
Copy and paste the code block below in a new empty openSCAD project to test that pathbuilder can indeed be found:

```
include <pathbuilder.scad>

svgShape("m 0 0 32chamfer10h20fillet2v10segment10 10 10h10fillet2v-10fillet2l35 20fillet2L40 50fillet2v-10h-10Segment0 10-30z");
```
