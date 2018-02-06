This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

"Symbolic" music analysis here means the analysis of either MIDI files or text representations of scores.

# Representing scores

Load and display a MIDI file:
```
mus.score('song.mid')
```

Load only the first ten notes of the MIDI file:
```
mus.score('song.mid','Notes',1:10)
```

Load only the first five seconds of the MIDI file.
```
mus.score('song.mid','EndTime',5)
```

Try with other MIDI files.

# Signal processing of scores

## Pitch analysis

Represent the score as a succession of pitch values.
```
p = mus.pitch('song.mid')
```

Compute the pitch histogram of the result.
```
sig.histogram(p)
```

Similarly, compute pitch interval histogram.
```
p = mus.pitch('song.mid','Inter')
sig.histogram(p)
```

In the previous examples, the pitch curve contains one number for each successive note. It is also possible to generate a curve regularly sampled, for instead every .1 second.
```
p = mus.pitch('song.mid','Sampling',.1)
```

This regular sampling enables to use `sig.autocor` to detect periodicity.
```
sig.autocor(p)
```

## Harmonic analysis

The distribution of pitches can be shown also as a chromagram.
```
mus.chromagram('song.mid')
```

From that point, harmonic analysis can be performed in the same way as for an audio file:
```
mus.keystrength('song.mid')
mus.key('song.mid')
mus.majorness('song.mid')
mus.keysom('song.mid')
```

The analysis can be performed on a moving window using frame decomposition:
```
mus.chromagram('song.mid','Frame')
mus.key('song.mid','Frame','FrameSize',3,'FrameHop',.5)
```

## Metrical analysis

The sequence of notes can be turned into a regularly sampled onset "detection" curve:
```
e = aud.events('song.mid')
```

Periodicities can be detected in this curve:
```
sig.autocor(e)
```

This correspond to the estimation of tempo and pulse clarity:
```
mus.tempo('song.mid')
mus.pulseclarity('song.mid')
```

Tempo can be tracked on a moving window:
```
mus.tempo('song.mid','Frame')
mus.pulseclarity('song.mid','Frame')
```

# Symbolic analysis of scores

## Pitch spelling ##

Find the diatonic pitch representation (for each note: its letter and accident) corresponding to the MIDI sequence:
```
mus.score('song.mid','Spell')
```

Very rudimentary algorithm integrated for the moment.

## Local grouping ##

Local grouping based on temporal proximity, shown in blue rectangles:
```
mus.score('song.mid','Spell','Group')
```

Try with other MIDI files such as _auclair.mid_ and _mozart.mid_.

## Ornamentation Reduction ##

Show broderies (in red rectangles) and passing notes (in grey):
```
mus.score('song.mid','Spell','Group','Broderie','Passing')
```

Try with other MIDI files such as _auclair.mid_ and _mozart.mid_.

## Motivic analysis ##

Find repeated motifs in the MIDI file _auclair.mid_:
```
mus.score('auclair.mid','Motif')
```

In the previous example, the motivic analysis is carried out only on pitch and pitch intervals. Add rhythm:
```
mus.score('auclair.mid','Motif','Onset')
```

Do the same with the MIDI file _mozart.mid_:
```
mus.score('mozart.mid','Motif')
```

So far, the pitch analysis is made only on the chromatic MIDI pitch information. To add diatonic information, we need to add the pitch spelling:
```
mus.score('mozart.mid','Motif','Spell')
```

The local grouping can be used to construct the syntagmatic network, and find ornamented motifs:
```
mus.score('mozart.mid','Motif','Spell','Group')
```

The version of the motivic analysis algorithms currently integrated in the MiningSuite are just experimental tests.

## To be continued... ##

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).