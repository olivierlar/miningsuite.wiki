Estimates the amount of high frequency in the signal by fixing a cut-off frequency, and measuring the amount of energy above that frequency (Juslin, 2000). The result is expressed as a number between 0 and 1.

aud.brightness accepts either:
* sig.Spectrum objects, or
* sig.signal objects (same as for sig.spectrum)
* file name or the ‘Folder’ keyword

# Frame decomposition

aud.brightness(..., ‘Frame’, ...) performs first a frame decomposition, with by default a frame length of 50 ms and half overlapping. For the specification of other frame configuration using additional parameters, cf. the previous mirframe vs. ‘Frame’ section.

# Options

* aud.brightness(..., 'CutOff’, f) specifies the frequency cut-off, in Hz. Default value: 1500 Hz. The value 1000 Hz has been proposed in (Laukka, Juslin and Bresin, 2005), and the value of 3000 Hz has been proposed in (Juslin, 2000).
* aud.brightness(..., ‘MinRMS’, m) specifies the threshold m, as a value from 0 to 1, for the detection of quasi-silent frames, for which no value is given. For a given frame, if the RMS of the input spectrogram is below m times the highest RMS value over the frames, NaN is returned. default value: m = .005