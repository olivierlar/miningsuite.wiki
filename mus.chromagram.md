The chromagram, also called Harmonic Pitch Class Profile, shows the distribution along the pitches or pitch classes.

# Analysis of signal

The chromagram shows the distribution of energy along the pitches or pitch classes.
* First the spectrum is computed in the logarithmic scale, with selection of, by default, the 20 highest dB, and restriction to a certain frequency range that covers an integer number of octaves, and normalization of the audio waveform before computation of the FFT.`s = mirspectrum(..., ‘dB’, 20, ‘Min’, fmin, ‘Max’, fmax, ‘NormalInput’,‘MinRes’, r, ‘OctaveRatio’, .85)`
  * The minimal frequency fmin is specified by the ‘Min’ option (cf. below).
  * The maximal frequency fmax is at least equal to the ‘Max’ option, but the frequency range is extended if necessary in order to obtain an integer number of octaves.
  * The minimal frequency resolution of the spectrum is chosen such that even lowest chromas will be segregated from the spectrum. It is based on the number of chromas per octave r (‘Res’ option , cf. below). Lowest frequencies are ignored if they do not meet this resolution constraint, and a warning message is sent by mirspectrum (cf. ‘OctaveRatio’ keyword).
* The chromagram is a redistribution of the spectrum energy along the different pitches (i.e., “chromas”):
c = mirchromagram(s, ‘Wrap’, ‘no’)
* If the ‘Wrap’ option is selected, the representation is wrapped along the 12 pitch classes:
c = mirchromagram(c, ‘Wrap’, ‘yes’)

## Flowchart Interconnections

The ‘Min’ and ‘Max’ range used in mirspectrum can be tuned directly in mus.chromagram, as well as the ‘dB’ threshold (that can be written ‘Threshold’ as well). These parameters are set by default to Min = 100 Hz, Max = 5000 Hz (Gómez, 2006) and Threshold = 20 dB. However, it seems that the spectrum should span as closely as possible an integer number of octaves, in order to avoid emphasizing particular pitches covered more often than others. Hence the higher limit of the frequency range of the spectrum computation is increased accordingly. Hence for the default parameters value (Min = 100 Hz, Max = 5000 Hz), the actual maximum frequency fmax is set to 6400 Hz. The ‘MinRes’ value corresponds to the ‘Res’ chromagram resolution parameter, as explained in the option section below.

mus.chromagram accepts either:
* sig.Spectrum objects,
* sig.signal objects , where the audio waveform can be segmented (using sig.segment), decomposed into channels (using sig.filterbank), and/or decomposed into frames (using sig.frame or the ‘Frame’ option, with by default a frame length of 200 ms and a hop factor of .05),
* file name or the ‘Folder’ keyword.

## Frame decomposition

mus.chromagram(..., ‘Frame’, ...) performs first a frame decomposition, with by default a frame length of 200 ms and a hop factor of 5% (10 ms). For the specification of other frame configuration using additional parameters, cf. [this page](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option).

## Options

* c = mus.chromagram(..., ‘Tuning’, t) specifies the frequency (in Hz.) associated to  chroma C. Default value, t = 261.6256 Hz.
* c = mus.chromagram(..., ‘Triangle’) weights the contribution of each frequency with respect to the distance with the actual frequency of the corresponding chroma.
* c = mus.chromagram(..., 'Weight’, o) specifies the relative radius of the weighting window, with respect to the distance between frequencies of successive chromas.
  * o = 1: each window begins at the centers of the previous one.
  * o = .5: each window begins at the end of the previous one. (default value)
* c = mus.chromagram(..., ‘Res’, r) indicates the resolution of the chromagram in number of bins per octave. Default value, r = 12.

# Analysis of score

The chromagram shows the distribution of note durations along the pitches or pitch classes.

# Post-processing operations

* c = mus.chromagram(..., 'Wrap’, w) specifies whether the chromagram is wrapped or not.
  * w = ‘yes’: groups all the pitches belonging to same pitch classes (default value)
  * w = ‘no’: pitches are considered as absolute values.
* c = mus.chromagram(..., 'Center’) centers the result.
* c = mus.chromagram(..., 'Normal’, n) normalizes the result, using the n-norm. The default value is n = Inf, corresponding to a normalization by the maximum value. n = 0 toggles off the normalization. Alternative keyword: ‘Norm’.
* c = mus.chromagram(..., 'Pitch’, p) specifies how to label chromas in the figures.
  * p = ‘yes’: chromas are labeled using pitch names (default)
  * p = ‘no’: chromas are labeled using MIDI pitch numbers.

# Accessible Output
[Accessible using the `get` method.](https://github.com/olivierlar/miningsuite/wiki/Advanced-use#get-method)

* `'Magnitude'`: same as `'Data'`
* `'Chroma'`: the chroma related to each magnitude (same as `'Pos'`)
* `'ChromaClass'`: the chroma class (‘A’, ‘A#’, ‘B’, etc.) related to each chroma
* `'ChromaFreq'`: the central frequency of each chroma, in the unwrapped representation
* `'Register'`: the octave position
* `'PitchLabel'`: whether the chroma are represented as simple numeric positions (0), or as couples (ChromaClass, Register) (1).
* `'Wrap'`: whether the chromagram is represented along all possible chromas (0), or along the 12 chroma-classes only (1).