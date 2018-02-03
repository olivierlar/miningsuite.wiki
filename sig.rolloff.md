Estimates the amount of high frequency in the signal by finding the frequency such that a certain fraction of the total energy is contained below that frequency. This ratio is fixed by default to .85 (following Tzanetakis and Cook, 2002), other have proposed .95 (Pohle, Pampalk and Widmer, 2005).

sig.rolloff accepts either:
* sig.Spectrum objects, or
* sig.signal objects (same as for sig.spectrum),
* file name or the ‘Folder’ keyword.

# Frame decomposition

sig.rolloff(..., ‘Frame’, ...) performs first a frame decomposition, with by default a frame length of 50 ms and half overlapping. For the specification of other frame configuration using additional parameters, cf. [this page](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option).

# Options

* sig.rolloff(..., 'Threshold’, p) specifies the energy threshold, as a percentage. Default value: .85