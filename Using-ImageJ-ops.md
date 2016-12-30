The namespace `funimage.imagej.ops` creates Clojure functions to complement the current [imagej-ops](https://github.com/imagej/imagej-ops) commands. [imagej-ops](https://github.com/imagej/imagej-ops) also provides a namespacing mechanism, and Funimage provides access to imagej-ops namespaces as child namespaces of `funimage.imagej.ops`.

An example of a Funimage function that wraps an [imagej-ops](https://github.com/imagej/imagej-ops) command is:

`funimage.imagej.ops.morphology/dilate`

In this example, `morphology` is the namespace from imagej-ops, and `dilate` is the function.

Example usage is provided here: https://github.com/funimage/funimage/blob/master/test/funimage/test/imagej/ops.clj#L16

## Notes:

The interface isn't finished, so we don't have automatic creation of documentation for these commands yet. However, if you are in a REPL inside a ns where you have this require:

```(ns testing-ops
   (:require [funimage.imagej.ops :as ops]))```

Then you can access the atom:

```
testing-ops> @ops/ops-namespaces
[funimage.imagej.ops.math funimage.imagej.ops.zernike funimage.imagej.ops.geom funimage.imagej.ops.transform funimage.imagej.ops.copy funimage.imagej.ops.threshold funimage.imagej.ops.imagemoments funimage.imagej.ops.topology funimage.imagej.ops.stats funimage.imagej.ops.image funimage.imagej.ops.filter funimage.imagej.ops.create funimage.imagej.ops.logic funimage.imagej.ops.haralick funimage.imagej.ops.deconvolve funimage.imagej.ops.convert funimage.imagej.ops.morphology funimage.imagej.ops.lbp funimage.imagej.ops.labeling funimage.imagej.ops.tamura funimage.imagej.ops.hog funimage.imagej.ops.thread]
```

which contains a sequence of ops namespace that have been created. You can then get a list of definitions within those namespace (as of this version, the only definitions correspond to imagej-ops commands).

```
testing-ops> (ns-interns 'funimage.imagej.ops.morphology)
{erode #'funimage.imagej.ops.morphology/erode, fillHoles #'funimage.imagej.ops.morphology/fillHoles, floodFill #'funimage.imagej.ops.morphology/floodFill, open #'funimage.imagej.ops.morphology/open, dilate #'funimage.imagej.ops.morphology/dilate, close #'funimage.imagej.ops.morphology/close, extractHoles #'funimage.imagej.ops.morphology/extractHoles, topHat #'funimage.imagej.ops.morphology/topHat, blackTopHat #'funimage.imagej.ops.morphology/blackTopHat}
```
