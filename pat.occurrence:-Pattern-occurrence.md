# General description

A pattern occurrence represents one repetition of a pattern realised by a set of notes in the analysed document. An elementary pattern occurrence indicates that one particular note in the document is a repetition of an elementary pattern. In other cases, a pattern occurrence is an extension of its largest prefix, which is another pattern occurrence. In any case, a pattern occurrence simply connects one note in the document with one pattern in the pattern tree.

Pattern occurrences are structured in prefix trees: each pattern occurrence is a node in the tree, and each successive parent corresponds to each successive prefix of the pattern occurrence.

# Properties

- `pattern`: the pattern that is repeated
- `prefix`: the parent of the node in the pattern occurrence tree. This corresponds to the longest prefix of the pattern occurrence.
- `suffix`: the last note.
- `extensions`: the children of the node in the pattern occurrence tree. This corresponds to the different possible extensions of the pattern occurrence.
- `specific`: cell arrays containing pattern occurrences that are more specific.
- `general`: cell arrays containing pattern occurrences that are more general.
- `cycle`, …
- `id`: an ID number reserved to this pattern occurrence.

# Construction method

`pat.pattern(`_root_`,`_parent_`,`_desc_`,`_paramstruct_`)` creates a new pattern by adding a new node in the pattern tree _root_, as a child of the node _parent_, related to the description _desc_ and to the [parametric space](https://github.com/olivierlar/miningsuite/wiki/seq.paramstruct:-parametric-structure) _paramstruct_.

At the [initialisation of the pattern tree](https://github.com/olivierlar/miningsuite/wiki/pat.init:-Initialisation-of-the-pattern-tree), the root of the tree is constructed by setting _root_, _parent_ and _desc_ to the empty array `[]`.

The new node is given a specific `address` (which is also stored in _root_`.address` as the latest address assigned).

The associative `memory` is initialised by calling `pat.creatememory`.