The flatness indicates whether the distribution is smooth or spiky, and results from the simple ratio between the geometric mean and the arithmetic mean.

sig.flatness accepts either:
* sig.Spectrum objects
* If the input is a waveform, a file name, or the ‘Folder’ keyword, the centroid is computed on the spectrum (spectral centroid).
* any other distribution

# Frame decomposition

‘Frame’ performs first a frame decomposition, with by default a frame length of 50 ms and half overlapping. For the specification of other frame configuration using additional parameters, cf. [this page](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option).