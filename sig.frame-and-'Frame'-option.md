The analysis of a whole temporal signal leads to a global description of the average value of the feature under study. In order to take into account the **dynamic evolution** of the feature, the analysis has to be carried out on a **short-term window** that moves chronologically along the temporal signal. Each position of the window is called a **frame**.

# Flowchart Interconnections

`sig.frame` accepts as input any temporal object:

* a `sig.signal` waveform: an audio waveform, an envelope, the temporal evolution of a scalar data, such as fluxes in particular (sig.flux), etc.

* file name or the `‘Folder’` keyword,

# Syntax

The frames can be specified as follows:

* **`sig.frame(…,‘FrameSize’,w,wu)`**, where `w` is the length of the window (default: .05 seconds); `u` is the unit, either
`‘s’` (seconds, default unit) or `‘sp’` (number of samples).
* **`sig.frame(…,‘FrameHop',h,hu)`** where `h` is the hop factor, or distance between successive frames (default: half overlapping: each frame begins at the middle of the previous frame), `u` is the unit, either `‘/1’` (ratio with respect to the frame length, default unit), `'%'` (ratio in percentage), `‘s’` (seconds), `‘sp’` (number of samples) or `‘Hz’` (hertz), i.e., number of frames per second: the exactness of the frame rate is ensured and may cause a slight fluctuation of the elementary hop distances.

# Chaining of operations

Suppose we load an audio file:
**`a = sig.input(‘mysong.wav’)`**
then we decompose into frames
**`f = sig.frame(a) `**
then we can perform any computation on each of the successive frame easily. For instance, the computation of the spectrum in each frame (or spectrogram), can be written as:
**`s = sig.spectrum(f)`**

# `‘Frame’` option

The two first previous commands can be condensed into one line, using the `‘Frame’` option.

**`a = sig.signal(‘mysong.wav’,’Frame’)`**

The three commands can be condensed into one line also using the `‘Frame’` option.

**`s = sig.spectrum(‘mysong.wav’,’Frame’)`**

The frame specifications can be expressed in the following way:

**`s = sig.spectrum(‘mysong.wav’,’FrameSize’,…,’FrameHop’,…)`**

It is also possible to specify just the hop factor using the following syntax:

**`s = sig.spectrum(‘mysong.wav’,’FrameHop’,…)`**

This `‘Frame’` option is available to most operators. Each operator uses specific default values for the `‘Frame’` parameters. Each operator can perform the frame decomposition where it is most suitable. For instance, (mironsets?)

# Accessible Output

[Accessible using the `get` method.](https://github.com/olivierlar/miningsuite/wiki/Advanced-use#get-method)

  * `'Fstarts'`: the starting temporal positions of each successive frame

  * `'Fends'`: the ending temporal positions of each successive frame

  * `'Frate'`:  the frame rate in Hertz, i.e. the number of frames computed for each second

  * `'Flength'`:  the frame length in seconds