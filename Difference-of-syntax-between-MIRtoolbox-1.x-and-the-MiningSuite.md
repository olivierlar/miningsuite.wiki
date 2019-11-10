Below are listed all the _MIRtoolbox_ operators in the same order as in the _MIRtoolbox_ Users' Manual. For each _MIRtoolbox_ operator is indicated the corresponding syntax in the _MiningSuite_.

1. Introduction
- [`miraudio`](#miraudio)
- [`mirgetdata`](#mirgetdata)
- [`get`](#get)
2. Basic operators
- [`miraudio`](#miraudio)
- [`mirframe` and `'Frame'`](#mirframe-and-frame)
- [`mirfilterbank`](#mirfilterbank)
- [`mirenvelope`](#mirenvelope)

Document incomplete, work in progress...

# `miraudio`

`miraudio` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.signal`](https://github.com/olivierlar/miningsuite/wiki/sig.signal)

`miraudio('Mono',0)` performed by default in the MiningSuite. `miraudio('Mono')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; ['Mix'](https://github.com/olivierlar/miningsuite/wiki/How-to-use-the-MiningSuite%3F#mix-option)

`miraudio('TrimStart')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.signal('Trim','JustStart')`

`miraudio('TrimEnd')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.signal('Trim','JustEnd')`

`miraudio('Channel')` :
  *  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.signal('Channel')` when selecting (a) particular channel(s) of a multi-channel audio (such as stereo)
  *  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.signal('FreqBand')` when selecting (a) particular band(s) of a filterbank output

`miraudio(`_v_`,`_sr_`)`, where _v_ is a column vector and _sr_ is the sampling rate of the signal, &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.Signal`](https://github.com/olivierlar/miningsuite/wiki/sig.Signal-(class))`(`_v_`,'Srate',`_sr_`)`

[Not implemented](https://github.com/olivierlar/miningsuite/wiki/MIRtoolbox-1.x-features-not-integrated-into-the-MiningSuite#miraudio): `'Normal'`, `'Label'`

`get(`...`,'Time')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `get(`...`,'Sdata')`
(cf. [Advanced Use](https://github.com/olivierlar/miningsuite/wiki/Advanced-use))

# `mirframe` and `'Frame'`

`mirframe` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.frame`](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option)

`mirframe(`...`,'Length',`...`)` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.frame(`...`,'FrameSize',`...`)`

`mirframe(`...`,'Hop',`...`)` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.frame(`...`,'FrameHop',`...`)`

`mirspectrum(`...`,'Frame')`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp;  `sig.spectrum(`...`,'Frame')`

`mirspectrum(`...`,'Frame',l,'s',h,'/1')`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp;  `sig.spectrum(`...`,'FrameSize',l,'s','FrameHop',h,'/1')`

`mirspectrum(`...`,'Frame','Hop',h,'/1')`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp;  `sig.spectrum(`...`,'FrameHop',h,'/1')`

`get(`...`,'FramePos')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `get(`...`,'Fstarts')`, `get(`...`,'Fends')`

`get(`...`,'FrameRate')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `get(`...`,'Frate')`
(cf. [Advanced Use](https://github.com/olivierlar/miningsuite/wiki/Advanced-use))

`get(`...`,'Framed')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; check if `get(`...`,'Frate')` is equal or different from `0`

# `mirfilterbank`

Default `mirfilterbank` (i.e., `mirfilterbank(`...`,'Gammatone')`) &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`aud.filterbank`](https://github.com/olivierlar/miningsuite/wiki/aud.filterbank)

`mirfilterbank(`...`,'2Channels')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `aud.filterbank(`...`,'2Channels')`

`mirfilterbank(`...`,'Manual'`,_f_`)` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.filterbank`](https://github.com/olivierlar/miningsuite/wiki/sig.filterbank)`(`...`,'CutOff'`,_f_`)`

Preselected filterbanks (`'Mel'`,`'Bark'`,`'Scheirer'`,`'Klapuri'`) are in `aud.filterbank`.

# `mirenvelope`

`mirenvelope ` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.envelope`](https://github.com/olivierlar/miningsuite/wiki/sig.envelope)

But if you use `'Mu'`, `'Lambda'` or `'Klapuri06'`, call [`aud.envelope`](https://github.com/olivierlar/miningsuite/wiki/aud.envelope) instead.

`mirenvelope(`...`,'Spectro','Frame',`...`) ` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `sig.envelope(`...`,'Spectro','SpectroFrame',`...`)`


# `mirspectrum`

`mirsepctrum`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.spectrum`](https://github.com/olivierlar/miningsuite/wiki/sig.spectrum) 

syntax of parameter is the same for `'Frame'` , `'Min'` ,`'Max'` , `'Window'` , `'Phase'` , `'MinRes'` , `'Res'` , `'Length'` , `'ZeroPad'` , `'WarningRes'` , `'ConstantQ'` , `'Normal'` , `'NormalLength'` , `'Power'` , `'dB'` , `'Smooth'` ,`'Gauss'` and,`'Timesmooth'` ,



# `mircepstrum`

`mircepstrum`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.cepstrum`](https://github.com/olivierlar/miningsuite/wiki/sig.cepstrum) 

syntax of parameter is the same for `'Frame'` , `'Freq'` ,`'Min'` , `'Max'` and `'Complex'`


# `mirautocor`

`mirautocor`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.autocor`](https://github.com/olivierlar/miningsuite/wiki/sig.autocor) 

syntax of parameter is the same for `'Frame'` , `'Min'` ,`'biased'` , `'unbiased'` , `'coeff'` , `'none'` , `'Freq'` , `'NormalWindow'` , `'Halfwave'` , `'Compress'` and 

# `mirflux`

`mirflux`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.flux`](https://github.com/olivierlar/miningsuite/wiki/sig.flux) 

syntax of parameter is the same for `'Frame'` ,`'Dist'` ,
`'Inc'` and `'Complex'` 

# `mirsum`

`mirsum`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.sum`](https://github.com/olivierlar/miningsuite/wiki/sig.sum) 

syntax of parameter is the same for `'Mean'`

# `mirpeaks`

`mirpeaks`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.peaks`](https://github.com/olivierlar/miningsuite/wiki/sig.peaks) 

syntax of parameter is the same for `'Total'` ,`'Order'`, `'Valleys'` ,`'Contrast'` ,`'Threshold'` ,`'Interpol'` , `'Reso'` and `'Normalize'` 

# `mirsegment`

`mirsegment`  &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; [`sig.segment`](https://github.com/olivierlar/miningsuite/wiki/sig.segment) 

syntax of parameter is the same for `p` ,`v` , `'Novelty'` ,`'HCDF'` and `'RMS'` 

# `mirgetdata`

`mirgetdata(a)` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `a.getdata`

cf. [Advanced Use](https://github.com/olivierlar/miningsuite/wiki/Advanced-use)

# `get`

`get(a,'Sampling')` &nbsp;&nbsp;&rightarrow;&nbsp;&nbsp; `get(a,'Srate')`

cf. [Advanced Use](https://github.com/olivierlar/miningsuite/wiki/Advanced-use)

# Document incomplete, work in progress...

Back to [Transition from MIRtoolbox](https://github.com/olivierlar/miningsuite/wiki/Transition-from-MIRtoolbox)