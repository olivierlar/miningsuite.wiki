This document presents a general overview of the approach for detecting repeated sequential [patterns](https://github.com/olivierlar/miningsuite/wiki/pat.pattern:-Pattern). It explains the general principles and the main mechanisms. 

## Online algorithm

_PatMinr_ is an online approach: for each successive note N read in the document, a set of operations is performed, as described in the module [Processing of a new note N](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#processing-of-a-new-note-n) below:

## Processing of a new note N

The main operations described in this section are coded in the [Process note](https://github.com/olivierlar/miningsuite/wiki/mus.score:-Symbolic-representation-and-analysis-of-music#process-note) routine in [`mus.score`](https://github.com/olivierlar/miningsuite/wiki/mus.score:-Symbolic-representation-and-analysis-of-music).

For each new [note](https://github.com/olivierlar/miningsuite/wiki/pat.note:-Note) N, we consider the previous note M. (In general, there can be several previous notes to consider one after the other.) 

We look at all the pattern [occurrences](https://github.com/olivierlar/miningsuite/wiki/pat.occurrence:-Pattern-occurrence) terminated by that previous note M, and for each pattern occurrence we check whether the new note N can extend that occurrence. This test is performed by calling the module [Memorising the new note N as a continuation of an occurrence O of a pattern P](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#memorising-the-new-note-n-as-a-continuation-of-an-occurrence-o-of-a-pattern-p). 

We also check whether the new note N creates the first prefix of a new pattern occurrence, by calling the module [Memorising the new note N as an occurrence of a new elementary pattern](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#memorising-the-new-note-n-as-an-occurrence-of-a-new-elementary-pattern).

The operations described in the sections below are coded in the [`pat.memorize`](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence) routine.

## Memorising the new note N as a continuation of an occurrence O of a pattern P

This module is decomposed into 2 main steps:

- [_Pattern recognition_](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-recognition): We check whether the description of the new note N is congruent with the description of any child C of P. If so, O is extended with the new note N as an occurrence of C.

<img src="https://github.com/olivierlar/miningsuite/blob/wiki/recognition.png" width="500">

- [_Pattern discovery_](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-discovery): We check any commonality between the description of any previous continuation of P and the description of the new note N. In this case, and under certain conditions, a new child C of P is created and the corresponding occurrences of P are extended accordingly into occurrences of C.

<img src="https://github.com/olivierlar/miningsuite/blob/wiki/discovery.png" width="600">

## Memorising the new note N as an occurrence of a new elementary pattern

Since an elementary pattern is an extension of the root pattern Ø, this module is actually a degenerated case of the previous one, where P = Ø, but without any occurrence O to extend.

- [_Pattern recognition_](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-recognition): We check whether the description of the new note N is congruent with the description of any child C of Ø. If so, the new note forms an occurrence of C.

<img src="https://github.com/olivierlar/miningsuite/blob/wiki/recognition_elementary.png" width="450">

- [_Pattern discovery_](https://github.com/olivierlar/miningsuite/wiki/pat.memorize:-Memorising-a-new-note-as-a-continuation-of-a-pattern-occurrence#pattern-discovery): We check any commonality between the description of any older note and the description of the new note. In this case, and under certain conditions, a new child C of Ø is created and the corresponding occurrences of C are created.

<img src="https://github.com/olivierlar/miningsuite/blob/wiki/discovery-elementary.png" width="600">