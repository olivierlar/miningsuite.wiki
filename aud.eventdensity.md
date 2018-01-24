Estimates the average frequency of events, i.e., the number of events detected per second.

# Frame decomposition

`aud.eventdensity(…,'Frame',…)` performs first a frame decomposition, with by default a frame length of 5 s and hop factor of 1 s. For the specification of other frame configuration using additional parameters, cf. [this page](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option).