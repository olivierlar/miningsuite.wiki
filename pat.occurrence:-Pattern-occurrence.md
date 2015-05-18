# General description

A pattern occurrence represents one repetition of a [pattern](https://github.com/olivierlar/miningsuite/wiki/pat.pattern:-Pattern) realised by a set of notes in the analysed document.
- An elementary pattern occurrence indicates that one particular note in the document is a repetition of an elementary pattern.
- In other cases, a pattern occurrence is an extension of its largest prefix, which is another pattern occurrence. 

In any case, a pattern occurrence simply connects one note in the document with one pattern in the pattern tree.

Pattern occurrences are structured in prefix trees: each pattern occurrence is a node in the tree, and each successive parent corresponds to each successive prefix of the pattern occurrence.

# Properties

- `pattern`: the pattern that is repeated
- `prefix`: the parent of the node in the pattern occurrence tree. This corresponds to the longest prefix of the pattern occurrence.
- `suffix`: the last note
- `extensions`: the children of the node in the pattern occurrence tree. This corresponds to the different possible extensions of the pattern occurrence.
- `specific`: cell array containing pattern occurrences that are [more specific](https://github.com/olivierlar/miningsuite/wiki/pat.occurrence:-Pattern-occurrence#general-and-specific-pattern-occurrences)
- `general`: cell array containing pattern occurrences that are [more general] (https://github.com/olivierlar/miningsuite/wiki/pat.occurrence:-Pattern-occurrence#general-and-specific-pattern-occurrences)
- `cycle`, …
- `id`: an ID number reserved to this pattern occurrence

# General and specific pattern occurrences

An occurrence _G_ of a pattern is _more general_ than an occurrence _S_ of another pattern — and _S_ is _more specific_ than _G_ — if the set of notes with the corresponding pattern descriptions in _G_ can be directly reconstructed from the set of notes with the corresponding pattern descriptions in _S_.

# Construction method

`pat.occurrence(`_patt_`,`_prefix_`,`_suffix_`)` creates a new occurrence of pattern _patt_ by extending the pattern occurrence _prefix_ with a new child. A new elementary pattern occurrence is constructed by specifying an empty array `[]` as _prefix_. The note realising this new pattern occurrence is given by _suffix_.

The constructed occurrence _O_ is linked to its more general and more specific occurrences. 
The constructed occurrence _O_ in also added  to the list of occurrences related to new note – i.e., _suffix_`.occurrences` — in the correct place so that the occurrences are ordered in decreasing order of specificity.