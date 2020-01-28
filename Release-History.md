# Version 0.11
In preparation

Changes since first beta version (0.10.1.1)

## _SigMinr_

Architecture change:
* It is now possible to modify values of options while calling a `main` routine. To do so, a new attribute `variable_options` has been added to `sig.design`. An additional argument in `sig.operate` enables to control this attribute.

New features:
* `sig.signal`: 
  * `'FWR'` option to perform Full Wave Rectification
  * `'FreqBand'` option to select particular frequency bands
  * `'Detrend'` option to remove trend from the signal
* `sig.crosscor`: [to document]
* `sig.sync`: [to document]
* `sig.cumsum`: [to document]
* `sig.norm`: [to document]
* `sig.peaks`:
  * `'Normalize'` can be set to `'No'`.
* `sig.frame`:
  * `'FrameHop'` accepts `'%'` unit.

Bug fixes:
* `sig.signal`:
  * `'Extract'` with `sig.Signal` input returned a signal shifted in time.
  * `'Trim'` returned a signal shifted in time.
* `sig.envelope`:
  * `'Smooth'` cropped the output signal incorrectly.
  * `'Gauss'` now cropped, in the same way as in MIRtoolbox. 
* `sig.spectrum`: 
  * last sample from FFT was missing.
  * frequency positions were incorrect.
  * `'Smooth'` forgot to divide by the filter size.
* `sig.design`: 
  * bug in `'files'` field when input is already a `sig.Signal`; `sig.design.show` not working either in this case.
* `sig.novelty`: 
  * Missing script added to distribution: convolve2.m by David Young, Department of Informatics, University of Sussex.
* `sig.frame`:
  * was not working with `sig.flux` input.
  * was not working with input with peak data. Now peak data is cleared.
* `sig.evaleach`: 
  * MIDI format checker could return error.

Improvements:
* `sig.signal`:
  * `'Folder'` can recognize non audio and non MIDI files (such as csv text files).
  * in graphical display of such text files, columns are displayed from top to bottom (instead of bottom up), and titles of columns are stored and indicated.
* `sig.Signal.display`:
  * text messages improved when input is not related to audio files.
  * in multi-channel mode, display of channel name or number.
  * in multi-channel mode, all signals have same resolution on Y axis.
  * display of variable-size data is shown with one color only (instead of random colours).
* `sig.evaleach`: avoids displaying warning `MATLAB:table:ModifiedAndSavedVarnames`.
* `sig.frame`: generalised to input where the `'sample'` dimension is the 3rd dimension.
* `sig.autocor`: summation across channel is not performed anymore by default when using the `'coeff'` option, but is controlled using a new option `'coeffXchannels'`.
* `sig.spectrum`: `'dB'`crop operation optimised in frame-decomposed mode.
* `sig.centroid`: various types: `'Direct'`,`'Distribution'`,`'Spectrum'`; data dimension can be chosen using `'Across'` option.
* `sig.sum` can be used to sum along any dimension, besides filterbank/channels.

Modifications:
* `sig.envelope`:
  * `'Diff'` was adding an extra zero value at the beginning. Now removed.

## _AudMinr_

Bug fixes:
* `aud.filterbank`: `'Mel'` was not working.

## _MusMinr_

Bug fixes:
* `mus.spectrum` with `'Cents'` option: the cents values were shifted with one bin error.
* `mus.tempo`: `'Resonance'` option was not taken into consideration.

## _VidMinr_

Was not working yet.

## _PhyMinr_

New module, dedicated to the analysis of physical movements, and in particular to motion capture.

# Version 0.10.1.1
Released on Feb 8, 2018 (Version number in Contents.m is set to 0.10)

Minor bug fix compared to 0.10.1:

- `sig.evaleach`: removal of fields in delimited text and spreadsheets was not working with recent versions of _Matlab_

# Version 0.10.1
Released on Feb 8, 2018 (Version number in Contents.m is set to 0.10)

Minor bug fixes compared to 0.10:

- `mus.keystrength`: gomezprofs.mat file was missing in the distribution.

- `mus.keysom`: keysomaudiodata.mat file was missing in the distribution.

# Version 0.10
Released on Feb 8, 2018 (Version number in Contents.m erroneously kept to 0.9.2.github)