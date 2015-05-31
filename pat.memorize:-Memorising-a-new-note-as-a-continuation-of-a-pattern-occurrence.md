# Syntax

`pat.memorize(`_occ_`,`_n_`,`_root_`,`_memo_`,`_options_`)` integrates the currently analysed [note](https://github.com/olivierlar/miningsuite/wiki/pat.note:-Note) _n_ as a continuation of the [occurrence](https://github.com/olivierlar/miningsuite/wiki/pat.occurrence:-Pattern-occurrence) _occ_ of a  [pattern](https://github.com/olivierlar/miningsuite/wiki/pat.pattern:-Pattern) stored in the pattern tree _root_.

_memo_ is the short term memory of the note previously played, or syntagmatic memory.

_options_ should contain the following fields:
- fields related to the choice of parameters to consider in the analysis. This depends on the domain of application. For music, cf...

# Content

The general principles of the method are presented more concisely in the [general overview of _PatMinr_](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach).

The module is decomposed into two steps:
- Firstly checking whether the new note _n_ lead to an extension of the occurrence _occ_ into an occurrence of a pattern already known. This corresponds to the [Pattern recognition](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-recognition) submodule described below.
- Secondly testing whether the continuation given by the new note _n_ is identical to the continuation of a previous occurrence, leading to a new pattern extension. This corresponds to the [Pattern discovery](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-discovery) submodule described below.

Let’s call _p_ the pattern related to the occurrence _occ_.

# Pattern recognition

This code of this submodule is located in  `pat.recognize`.

Each child _c_ of the pattern _p_ is considered one after the other. The description of the child is stored in a variable _d_.

##  Pattern generalisation

If the description of the new note corresponds only partially to _d_, the actual description _d_ considered in the following is the intersection of _d_ with the description of the new note _n_.

If the updated description _d_ is not a valid description, the analysis of this child _c_ is terminated.

Similarly, if there already exists a child _c’_ of _p_ with that description, the analysis of this child _c_ is terminated, since the other child _c’_ will be considered at some point anyway.

A new child _c’_ is created with that description _d_. All the occurrences of _c_ are copied as occurrences of _c’_. The associative memory of _c_ is also copied in the associative memory of _c’_. For the rest of the operations below, the variable _c_ is now set to _c’_.

## Elementary pattern redundancy avoidance

This test occurs only when _p_ is the root of the tree, i.e., _c_ is an elementary pattern. If there is already an occurrence of _c_ at note _n_, the pattern occurrence creation is aborted.

## Pattern occurrence creation

If the previous tests succeed, the occurrence _occ_ is extended as an occurrence of _c_.

# Pattern discovery

## Associative memory retrieval

The continuation of the occurrence _occ_ with the new note _n_ , which can be written (_occ_, _n_) is added to _p_`.memory`, i.e., the associative memory related to the continuation of pattern _p_. This means that the continuation (_occ_, _n_) is stored in all the individual parameter’s table composing the associative memory.

For any of those parameters, if there already exist one or several previous occurrences _occ’_ of _p_ followed each by a note _n’_ that has the same parameter value, a candidate for pattern extension is found, and the tests below ([Pattern redundancy avoidance](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-redundancy-avoidance-1) and [Pattern closure test](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-closure-test)) are carried out.

### Implementation

This associative memory retrieval is implemented as a `learn` method of the `pat.memostruct` class of the associative memory. This method goes through the different associative tables (of class `pat.memoparam`) related to the individual parameters, of class `pat.memoparam`, and call a `learn` method specific to the class `pat.memoparam`. The loop through the different fields of the tables is done by the method `map` related to the class `pat.memory`, which is the superclass of both `pat.memostruct` and `pat.memoparam`.

Once a candidate for pattern extension is found, the further tests presented below are integrated into the module `pat.discover`.

## Pattern redundancy avoidance

The pattern discovery attempt is aborted if _occ_ or _n_ is already stored in the associative memory for that particular parameter value.

The description _d_ of the child is computed as the common description of all the continuations _n’_ that are retrieved in the associative memory as well as the current continuation _n_.

If the resulting description _d_ is not valid any more, the pattern discovery attempt is aborted.

If the resulting description _d_ is already the description of a child of _p_, the pattern discovery attempt is aborted.

## Pattern closure test

A final test check makes sure that the candidate pattern is a _closed_ pattern, i.e., that it has more occurrences than any more specific pattern. In the [online](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#online-algorithm) approach followed in _PatMinr_, this simply means that a new pattern candidate is closed if there is no pattern occurrence more specific than the candidate pattern occurrence extension.

If the candidate pattern is simply a single note (_occ_ is empty), the test consists simply in checking that the description _d_ is more specific than any occurrence _o_ concluding in the current note _n_.

In the other case (extension of a pattern occurrence _occ_), we look at all the other occurrences _o_ concluding in _n_ and whose final description _d’_ is equal or more specific than _d_. We take the prefix _occ’_ of _o_ that terminates at the last note of _occ_. (If there is no such prefix, that occurrence _o_ is not considered any further.) If _occ’_ is equal or more specific than _occ_, that means that the occurrence _o_ is more specific than the candidate pattern extension, hence the candidate pattern is non-closed and therefore discarded.

If no pattern occurrence _o_ more specific than the candidate pattern occurrence extension has been found, the candidate pattern extension is therefore closed, and the test is successful.

## Pattern creation

Provided that the previous tests are successful, the new pattern is [created](https://github.com/olivierlar/miningsuite/wiki/pat.pattern:-Pattern#construction-method), stored in a variable _p’_.

Each previous occurrences _occ’_ of _p_ that is followed by a note _n’_ verifying the description _d_ is extended into an occurrence _ext’_ of _p’_. The current occurrence _occ_ is also extended into an occurrence _ext_ of _p’_.

In order to be able to further extend the new pattern occurrences, it is necessary to store the continuation of these occurrences in the associative memory of the new extended pattern. In the [online](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#online-algorithm) approach followed in _PatMinr_, the continuation of the current occurrence _ext_ will be properly memorised when calling the whole memorisation process [`pat.memorize`](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence) on the upcoming notes. However, for the previous occurrences _ext’_, this is too late to rely on that process. For that reason, for each of these older extended occurrences _ext’_, the whole process of [Associative memory retrieval](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#associative-memory-retrieval) is now carried out again, memorising the subsequent notes _n’_ as continuation of _ext’_.