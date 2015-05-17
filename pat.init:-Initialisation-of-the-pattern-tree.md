`pat.init(`_params_, _option_`)` initialises the pattern tree further used for pattern analysis.

It creates the root of the tree, which is a pattern without parent, without description, but using as underlying parametric structure (for the associative memory) _params_ of class `seq.paramstruct`.

If _option_`.child` is turned on, the initialisation also creates the first child of the tree, with empty description in the parametric structure _params_. The child is linked as more specific than the root.