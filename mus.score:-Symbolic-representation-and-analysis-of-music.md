`mus.score` is the single operator available for any type of analysis of music in a symbolic representation. "Symbolic" representation analysis here means the analysis of either MIDI files or text representations of scores.

# Syntax

`mus.score(`_input_, …`)`

where _input_ can be a file name (various formats…), the `'Folder'` keyword, a symbolic input (`mus.Sequence` type) an audio input (`sig.design` or `sig.data` type).

## Sequence preprocessing

`mus.score(`…`,'Notes',`_N_`)` loads only the notes whose indices (starting from 1) belong to the array of integers _N_.

`mus.score(`…`,'StartTime',`_T_`)` loads only the notes whose onset time is higher than or equal to _T_.

`mus.score(`…`,'EndTime',`_T_`)` loads only the notes whose onset time is lower than or equal to _T_.

## Analytical options

`mus.score(`…`,'Group')` performs local grouping.

`mus.score(`…`,'Motif')` performs motivic analysis by detecting sequential repetitions.

etc.

# Justification of the architecture

_MusMinr_ is adopting an _online_ approach of music analysis, where the notes composing a piece of music are considered in purely chronological order: For each successive note that is analysed, each analytical method infers a definite structural description explaining all the piece of music up to that note.
 
The unification of all the different aspects of music analysis into one single routine is motivated on the idea that all aspects of music are deeply interrelated. The different dimensions of music analysis need to be performed in parallel on the successive notes composing the pieces of music. 

# Structure of the implementation

First the arguments given to the `mus.score` call are processed in order to specify the chosen set of analytical options.

## Main routine

The main routine differs depending on the type of input data.

- If the input is a `sig.design` object, `mus.score` simply returns a new sig.design object where `mus.score` is added as a subsequent step. No further computation is performed.

- If the input is an audio object (`sig.data`), a transcription is carried out. First the [Initialisation](https://github.com/olivierlar/miningsuite/wiki/mus.score#initialisation) routine is carried out. Throughout the transcription, each time a note is detected, the symbolic analysis is performed by calling the [Process note](https://github.com/olivierlar/miningsuite/wiki/mus.score#process-note) routine. The result of the symbolic analysis can be used to guide the continuation of the transcription. (Under construction)

- If the input is the file name of a symbolic data (MIDI, etc.), the file is read entirely, producing a list of notes with their characteristics. A selection of notes is carried out if specified in the options. The  [Initialisation](https://github.com/olivierlar/miningsuite/wiki/mus.score#initialisation) routine is carried out. Then for each note in the sequence of music, the corresponding parameter (`mus.param` object) is computed and the [Process note](https://github.com/olivierlar/miningsuite/wiki/mus.score#process-note) routine is carried out.

- If the input is already a symbolic object (`mus.Sequence`), …

## Initialisation

The musical parameters structure [`mus.paramstruct`](https://github.com/olivierlar/miningsuite/wiki/mus.paramstruct:-Musical-parameters) is created.

For motivic analysis, [the pattern tree is initialised](https://github.com/olivierlar/miningsuite/wiki/pat.init:-Initialisation-of-the-pattern-tree).

For other analyses…

## Process note

The parameter of the note is created as a `mus.param` object. The note is created as a [`pat.note`](https://github.com/olivierlar/miningsuite/wiki/pat.note:-Note) object, and integrated into the sequence of notes.

Modal analysis, pitch spelling, etc.

For each previous note (syntagmatically connected):
- For motivic analysis, we check whether the new note extends any pattern occurrence concluded by the previous note. This corresponds to the step [Memorising the new note N as a continuation of an occurrence O of a pattern P](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#memorising-the-new-note-n-as-a-continuation-of-an-occurrence-o-of-a-pattern-p) in the [general description of _PatMinr_](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach).
- For passing note analysis, we check whether the previous note is a note passing towards the new note.

For motivic analysis, we check whether the new note starts the first prefix of a new pattern occurrence. This corresponds to the step [Memorising the new note N as an occurrence of a new elementary pattern](https://github.com/olivierlar/miningsuite/wiki/PatMinr:-General-overview-of-the-approach#memorising-the-new-note-n-as-an-occurrence-of-a-new-elementary-pattern).

Local grouping analysis.

Syntagmatic network update.