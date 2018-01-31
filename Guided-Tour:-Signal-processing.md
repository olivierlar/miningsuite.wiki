This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

Here are **examples** of operations that can be performed using the SigMinr module in the MiningSuite. In this tutorial, we are using an audio file as example, but these experiments can be carried out on any kind of signal.

```
a = sig.input('ragtime.wav','Extract',0,3,'s')
```
**loads** file 'ragtime.wav', **extracts** the first 3 seconds, and stores the result in variable `a`.
Note that if you add a semi-colon (';') at the end, the operation is not performed but the data flow is simply designed.

**!!WARNING: In upcoming release 0.10 (and current repository), sig.input is now called sig.signal**

```
b = sig.spectrum(a,'Power')
```
computes the **Power spectrum** of the waveform stored in variable `a`.

```
c = sig.rolloff(b)
```
computes the **spectral roll-off** related to the Power spectrum stored in variable `b`.

```
c.getdata
```
returns the **numerical values** themselves.

```
b = sig.spectrum('ragtime.wav','Frame','Power')
```
computes the power spectrogram (spectrum **for successive frames**) of the whole audio file ragtime.wav.

```
sig.rolloff(b)
```
computes the spectral roll-off for each successive frame.

```
c = sig.centroid(b)
```
computes the spectral **centroid** for each successive frame.

```
sig.mean(c)
```
computes the **mean** of `c` along frames.

```
sig.histogram(c)
```
computes the **histogram** of `c` along frames.

```
ac = sig.autocor('ragtime.wav')
```
computes **autocorrelation** function directly on the audio waveform.

```
e = sig.envelope('ragtime.wav')
```
extracts the energy **envelope** from the audio waveform.

```
ac = sig.autocor(e,'Max',2)
```
computes autocorrelation function **on the envelope curve**.

```
sig.peaks(ac)
```
detects **peaks** on the autocorrelation function.

```
ac = sig.autocor(e,'Max',2,'FrameSize',3,'FrameHop',.5)
sig.peaks(ac)
```
Same operation as before, but this time **computed frame by frame**, using a 3-second time window moving progressively with a 50% hop factor.

```
f = sig.filterbank('ragtime.wav','CutOff',[-Inf,500,Inf])
```
decomposes the initial audio file into 2 **channels** based on a **bank of 2 filters**: one low-pass with CutOff 500 Hz, and one high-pass with CutOff 500 Hz.

```
f.play
```
**plays each channel separately**.

```
e = sig.envelope(f)
```
extracts the envelope **for each channel separately**.

```
sig.peaks(e)
```
detects the peaks for each channel separately.

```
sig.sum(e)
```
**sums back** the channels altogether.

```
s = sig.spectrum('ragtime.wav','Frame')
m = sig.simatrix(s)
```
computes the **similarity matrix** between frames of the spectrogram.

```
n = sig.novelty(m)
```
computes the **novelty** curve from the similarity matrix.

```
p = sig.peaks(n)
sig.segment('ragtime.wav',p)
```
detects peaks from the novelty curve and **segments** the waveform at the temporal positions of those peaks.

Each operator accepts a set of options. There is a large list of operators available in SigMinr. Check the list of operators [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite) and learn more about each operator by clicking on the links.

SigMinr is dedicated solely to general-purpose signal processing. The AudMinr package includes specializations of some of the operators (such as envelope, spectrum, etc.) to audio and auditory modeling. Check the [Guided Tour related to audio and auditory modeling](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Audio-and-auditory-modelling).

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).