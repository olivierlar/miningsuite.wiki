# Syntax

`pat.memorize(`_occ_`,`_n_`,`_root_`,`_memo_`,`_options_`)` integrates the currently analysed note _n_ as a continuation of the pattern occurrence _occ_ in the pattern tree _root_. _memo_ is the short term memory of the note previously played, or syntagmatic memory.

_options_ should contain the following fields:

# Content

The module is decomposed into two steps:
- Firstly checking whether the new note _n_ lead to an extension of the occurrence _occ_ into an occurrence of a pattern already know. This corresponds to the Pattern recognition submodule described below.
- Secondly testing whether the continuation given by the new note _n_ is identical to the continuation of a previous occurrence, leading to a new pattern extension. This corresponds to the Pattern discovery submodule described below.

Let’s call _p_ the pattern related to the occurrence _occ_.

# Pattern recognition

Each child _c_ of the pattern _p_ is considered one after the other. The description of the child is stored in a variable _d_.

##  Pattern generalisation

If the description of the new note corresponds only partially to _d_, the actual description _d_ considered in the following is the intersection of _d_ with the description of the new note _n_.

If the updated description _d_ is not a valid description, the analysis of this child _c_ is terminated.

Similarly, if there already exists a child _c’_ of _p_ with that description, the analysis of this child _c_ is terminated, since the other child _c’_ will be considered at some point anyway.

A new child _c’_ is created with that description _d_. All the occurrences of _c_ are copied as occurrences of _c’_. The associative memory of _c_ is also copied in the associative memory of _c’_. For the rest of the operations below, the variable _c_ is now set to _c’_.

## Pattern redundancy

If there is already an extension of the occurrence _occ_ related to the same pattern _c_ and leading also to the new note _n_,  the analysis of this child _c_ is terminated.

## Pattern occurrence creation

If the previous tests succeed, the occurrence _occ_ is extended as an occurrence of _c_.

# Pattern discovery

## Associative memory retrieval

The continuation of the occurrence _occ_ with the new note _n_ , which can be written (_occ_, _n_) is added to _p_`.memory`, i.e., the associative memory related to the continuation of pattern _p_. This means that the continuation (_occ_, _n_) is stored in all the individual parameter composing the associative memory.

For any of those parameters, if there already exist one or several previous occurrences of _p_ followed each by a note that has the same parameter value, a candidate for pattern extension is found, and the validation tests below are carried out.

## Validation tests



## Pattern creation