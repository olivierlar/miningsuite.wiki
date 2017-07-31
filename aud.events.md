Estimation of a so-called **“onset” detection curve**, showing the successive bursts of energy corresponding to the successive events. A peak picking is automatically performed on the onset detection curve, in order to show the **estimated positions of the events** (corresponding to notes, or chords, etc.).

```
aud.events('ragtime')
```

![https://miningsuite.googlecode.com/svn/wiki/SigOnsets_ex1.png](https://miningsuite.googlecode.com/svn/wiki/SigOnsets_ex1.png)

# From audio signal

The onset detection curve can be computed in various ways:

* `aud.events(…,'Envelope’)` computes an amplitude envelope, using `sig.envelope` (default choice). The envelope extraction can be specified, as in `sig.envelope` using either `’Spectro’` or `’Filter’` option:
  * Either the `'Spectro'` option (default)
    * `aud.events(...,‘SpectroFrame’, fl, fh)` species the frame length fl (in s.) and the hop factor  fh (as a value between 0 and 1). Default values: fl = .1 s., fh = .1
    * the frequency reassigment method can be specified: ‘Freq’ (default), ‘Mel’, ‘Bark’ or ‘Cents’ (cf. mirspectrum).
    * aud.events(..., ‘PowerSpectrum’, 0) turns off the computation of the power of the spectrum.
    * aud.events(..., ‘Terhardt’) toggles on the ‘Terhardt’ operation (cf. mirspectrum).
    * aud.events(..., ‘PreSilence’) adds further frames at the beginning of the audio sequence by adding silence before the actual start of the sequence.
    * aud.events(..., ‘PostSilence’) adds further frames at the end of the audio sequence by adding silence after the actual end of the sequence.
  * or the ‘Filter’ option: Related options in mirenvelope can be specified: ‘FilterType’, ‘Tau’, ‘CutOff’, ’PreDecim’, ‘Hilbert’ with same default value than for mirenvelope.
    * aud.events(...,‘Filterbank’, N) specifies the number of channels for the filterbank decomposition (mirfilterbank): the default value being N = 40. N = 0 toggles off the filterbank decomposition.
    * aud.events(...,‘FilterbankType’, t) specifies the type of filterbank decomposition (cf. mirfilterbank).
    * aud.events(..., ‘PreSilence’) adds further silence at the beginning of the audio sequence.
    * aud.events(..., ‘PostSilence’) adds further silence at the end of the audio sequence.
  * sig.events(..., ‘Sum’, ‘off’) toggles off the channel summation (sig.sum) that is performed by default.
  * Other available options, related to sig.envelope: ‘HalfwaveCenter’, ‘Log’, ‘MinLog’, ‘Mu’, ‘Power’, ‘Diff’, ‘HalfwaveDiff’, ‘Lambda’, ‘Center’, ‘Smooth’, ‘PostDecim’, ‘Sampling’, ‘UpSample’, all with same default as in sig.envelope. In addition, sig.envelope’s ‘Normal’ option can be controlled as well, with a default set to 1.
* sig.events(..., ‘SpectralFlux’) computes a spectral flux. Options related to mirflux can be passed here as well: 
  * ‘Inc’ (toggled on by default here),
  * ‘Halfwave’ (toggled on by default here),
  * ‘Complex’ (toggled off by default as usual),
  * ‘Median’ (toggled on by default here, with same default parameters than in mirflux)

Whatever the chosen method, the detection curve is finally converted into an envelope (using mirenvelope), and further operations are performed in this order:
* ‘Center’ (performed if ‘Center’ was specified while calling mirevents).
* ‘Normal’ (always performed by default).

aud.events accepts as input data type either:
* envelope curves (resulting from sig.envelope),
* fluxes (resulting from sig.flux)
* waveforms, which can be:
  * segmented (using sig.segment), 
  * decomposed into channels (using sig.filterbank),
  * decomposed into frames or not (using sig.frame):
    * if the audio waveform is decomposed into frames, the detection curve will be based on the spectral flux;
    * if the audio waveform is not decomposed into frames, the default detection curve will be based on the envelope;
* file name or the ‘Folder’ keyword,
* any other object: it is decomposed into frames (if not already decomposed) using the parameters specified by the ‘Frame’ option; the flux will be automatically computed by default.

# From symbolic sequence

Each event in the sequence generates a burst in the signal. They are summed together.

# Event detection

* aud.events(..., 'Detect’, d) specifies options related to the peak picking from the detection curve:
  * d = ‘Peaks’ (default choice): local maxima are chosen as event positions;
  * d = ‘Valleys’: local minima are chosen as event positions;
  * d = 0, or ‘no’, or ‘off’: no peak picking is performed.

Options associated to the mirpeaks function can be specified as well. In particular:
* aud.events(..., ‘Contrast’, c) with default value here c = .01, 
* aud.events(..., ‘Threshold’, t) with default value here t = 0.
* aud.events(..., ‘Single’) selects only the highest peak.

# Segmentation

The temporal localization of events can be used for segmentation of the initial waveform:

```
o = aud.events(‘ragtime.wav’); sig.segment(‘ragtime.wav’, o)
```

# Frame decomposition

The detection curve can be further decomposed into frames if the ‘Frame’ option has been specified, with default frame length 3 seconds and hop factor of 10% (0.3 second).

# Preselected Model

Complete (or nearly complete) models are available:
* aud.events(..., ‘Scheirer’) follows the model proposed in (Scheirer, 1998). Il corresponds to 
```
aud.events(..., ‘Filter’, ’FilterbankType’, ‘Scheirer’, ‘FilterType’, ‘HalfHann’, ‘Sampling’, 200, ‘HalfwaveDiff’, ‘Sum’, 0, ‘Detect’, 0)
```