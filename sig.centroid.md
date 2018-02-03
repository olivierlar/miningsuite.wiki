Statistical description of distributions, such as spectral distribution (sig.spectrum). Centroid is the first statistical moment, also called the mean. It is the geometric center (centroid) of the distribution and is a measure of central tendency for the random variable.

sig.centroid accepts either:
* sig.Spectrum objects
* If the input is a waveform, a file name, or the ‘Folder’ keyword, the centroid is computed on the spectrum (spectral centroid).

# Frame decomposition

‘Frame’ performs first a frame decomposition, with by default a frame length of 50 ms and half overlapping. For the specification of other frame configuration using additional parameters, cf. [this page](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option).