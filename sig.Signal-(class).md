`sig.Signal` creates a signal waveform based on the numeric data provided as input.

# Accepted input formats

* Matlab column vector containing the signal data. It is turned into a `sig.data` object where the first dimension is assigned to the `'sample'` dimension.
* `sig.data` object

# Options

* `sig.Signal(`...`,'Name',`_n_`)` indicates the name _n_ of the type of data. Default value: `'Signal'`.
* `sig.Signal(`...`,'Unit',`_u_`)` indicates the unit _u_ of the data. Default value: `''`.
* `sig.Signal(`...`,'XName',`_n_`)` indicates the name _n_ of the abscissa axis. Default value: `''`.
* `sig.Signal(`...`,'XUnit',`_u_`)` indicates the unit _u_ of the abscissa axis. Default value: `''`.
* `sig.Signal(`...`,'Xstart',`_s_`)`
* `sig.Signal(`...`,'Xdata',`_d_`)`
* `sig.Signal(`...`,'Sstart',`_s_`)`
* `sig.Signal(`...`,'Send',`_e_`)`
* `sig.Signal(`...`,'Srate',`_f_`)` indicates the sampling rate _f_.
* `sig.Signal(`...`,'Ssize',`_s_`)`
* `sig.Signal(`...`,'Frate',`_f_`)`
* `sig.Signal(`...`,'flength',`_l_`)`
* `sig.Signal(`...`,'FbChannels',`_c_`)`

# Properties

* `yname`
* `yunit`
* `Ydata`
* `label`
* `Xaxis`
* `xstart`
* `xsampling`
* `xunsampled`
* `Sstart`
* `Send`
* `Srate`
* `Ssize`
* `Frate`
* `Flength`
* `celllayers`
* `peakindex`
* `peakprecisepos`
* `peakpreciseval`
* `peakdim`
* `fbchannels`
* `interpolable`
* `date`
* `ver`
* `design`

## Dependent properties

* `xdata`
* `xname`
* `xunit`
* `saxis`
* `sdata`
* `faxis`
* `fstarts`
* `fends`
* `fcenters`
* `polyfile`
* `combinables`
* `files`
* `peakpos`
* `peakval`