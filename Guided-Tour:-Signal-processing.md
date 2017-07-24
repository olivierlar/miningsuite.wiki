This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

Here are examples of operations that can be performed using the SigMinr module in the MiningSuite.

```
a = sig.input('ragtime.wav','Extract',0,60,'s')
```
loads file 'ragtime.wav' and extracts the first minute, and stores the result in variable a.
Note that if you add a semi-colon (';') at the end, the operation is not performed but the data flow is simply designed.

```
b = sig.spectrum(a,'Power');
```
computes the Power spectrum based on the FFT stored in the variable `a` defined in previous line.

```
c = sig.rolloff(b)
```
computes the spectral roll-off related to the Power spectrum stored in variable `b`.

```
c.getdata
```
returns the numerical values themselves.

```
b = sig.spectrum('ragtime.wav','Frame','Power');
```
computes the power spectrogram (spectrum for successive frames) of the whole audio file ragtime.wav.

```
c = sig.rolloff(b)
```
computes the spectral roll-off for each successive frame.

```
ac = sig.autocor('ragtime.wav')
```
computes autocorrelation function directly on the audio waveform.

```
e = sig.envelope('ragtime.wav')
```
extracts the energy envelope from the audio waveform.

```
ac = sig.autocor(e,'Max',5)
```
computes autocorrelation function on the envelope curve.

```
sig.peaks(ac)
```
detects peaks on the autocorrelation function.

```
ac = sig.autocor(e,'Max',5,'FrameSize',3,'FrameHop',.5)
sig.peaks(ac)
```
Same operation as before, but this time computed frame by frame, using a 3-second time window moving progressively with a 50% hop factor.

There is a large list of operators available in SigMinr. Check the list [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite).

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).