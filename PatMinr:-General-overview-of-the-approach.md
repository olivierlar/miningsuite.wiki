This document presents a general overview of the approach in order to explain the general principles and the main mechanisms. 

# Online algorithm

_PatMinr_ is an online approach: for each successive note read in the document, a set of operations is performed, as described in the next module ‘_Processing of a new note_’.

# Processing of a new note

For each new note, we consider the previous note. (In general, there can be several previous notes to consider one after the other.) 

We look at all the pattern occurrences terminated by that previous note, and for each pattern occurrence we check whether the new note can extend that occurrence. This test is performed by calling the module ‘_Memorising the continuation of a pattern occurrence by a new note_’. 

We also check whether the new note creates the first prefix of a new pattern occurrence, by calling the module ‘_Memorising a new note as an elementary pattern_’.

# Memorising a new note as a continuation of an occurrence O of a pattern P

This module is decomposed into 2 main steps:

- _Pattern recognition:_ We check whether the description of the new note is congruent with the description of any child C of P. If so, O is extended with the new note as an occurrence of C.

- _Pattern discovery_: We check any commonality between the description of any previous continuation of P and the description of the new note. In this case, and under certain conditions, a new child C’ of P is created and the corresponding occurrences of P are extended accordingly into occurrences of C.

# Memorising a new note as an occurrence of a new elementary pattern

Since an elementary pattern is an extension of the root pattern Ø, this module is actually a degenerated case of the previous one, where P = Ø, but without any occurrence O to extend.

- _Pattern recognition_: We check whether the description of the new note is congruent with the description of any child C of Ø. If so, the new note forms an occurrence of C.

- _Pattern discovery_: We check any commonality between the description of any older note and the description of the new note. In this case, and under certain conditions, a new child C’ of Ø is created and the corresponding occurrences of C are created. 