Statistical description of distributions, such as spectral distribution (sig.spectrum). Centroid is the first statistical moment, also called the mean. It is the geometric center (centroid) of the distribution and is a measure of central tendency for the random variable.

sig.centroid accepts either:
* sig.Spectrum objects
* If the input is a waveform, a file name, or the ‘Folder’ keyword, the centroid is computed on the spectrum (spectral centroid). For quasi-silent frames, as specified by the ‘MinRMS’ option, NaN is returned.
* any other distribution

# Frame decomposition

‘Frame’ performs first a frame decomposition, with by default a frame length of 50 ms and half overlapping. For the specification of other frame configuration using additional parameters, cf. sig.frame.

# Options

* When the input contains peaks (using sig.peaks), sig.centroid(..., ‘Peaks’, i) will compute the centroids of the distribution of peaks. The argument i accepts two arguments:
  * i = ‘NoInterpol’: the centroid is computed on the non-interpolated peaks (default choice),
  * i = ‘Interpol’: the centroid is computed on the interpolated peaks (cf. ‘Interpol’ option in mirpeaks).

* sig.centroid(..., ‘MinRMS’, m) specifies the threshold m, as a value from 0 to 1, for the detection of quasi-silent frames, for which no value is given. For a given frame, if the RMS of the input (for spectral centroid, the input is each frame of the spectrogram, etc.) is below m times the highest RMS value over the frames, NaN is returned. default value: m = .005
* sig.centroid(..., ‘MaxEntropy’, h) specifies the threshold h, as a value from 0 to 1, for the detection of quasi-flat frames, for which no value is given. For a given frame, if the entropy of the input (for spectral centroid, the input is each frame of the spectrogram, etc.) is over m, NaN is returned. default value: m = .95