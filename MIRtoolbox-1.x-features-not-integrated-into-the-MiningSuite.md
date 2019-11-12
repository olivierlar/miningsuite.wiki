This page documents all the features in _MIRtoolbox_ 1.x features that have not been integrated into the _MiningSuite_. For each missing feature, it is explained why the feature has not been implemented. It is also indicated if its addition is planned.

# `miraudio`

- `'Extract'`: Additional optional arguments `'Middle'` and `'End'`: Will be integrated whenever the need arises

- `'Normal'`: The necessity of normalising the audio waveform needs to be discussed extensively before implementing this eventually.

- `'Label'`: _mirclassify_ is not integrated into _MiningSuite_.

- Summation of waveforms using `+`. Marginal use

- `'Centered'` and `'NBits'` output fields: useless

# `mirframe`

- for the `'Hop'` method: `'%'`


# `mirenvelope`

- `'PreSilence'`, `'PostSilence'` and `'AcrossSegments'`

- for the `'Filter'` method: `'Trim'`

- for the `'Spectro'` method: `'Freq'`, `'Mel'`, `'Bark'`, `'Cents'` and `'Terhardt'`

# `mirspectrum`

- for the `'Terhardt'` method

- for the `'Resonance'` method: `'ToiviainenSnyder'`, `'Fluctuation'`

- `'Cents'`

- `'Collapsed'`

- `'Mel'`

- `'Mask'`

- `'Prod'`

- `'Sum'`

# `mirflux`

`'SubBand'`, `'Halfwave'` and `'Median'`

# `mirpeaks`

`'Pref'`, `'Nearest'` , `'Extract'`, `'Only'`, `'Track'` and `'CollapseTracks'`, 

# Document incomplete, work in progress...

Back to [Transition from MIRtoolbox](https://github.com/olivierlar/miningsuite/wiki/Transition-from-MIRtoolbox)