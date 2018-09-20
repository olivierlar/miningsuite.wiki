`sig.Signal` creates a signal waveform based on the numeric data provided as input.

# Accepted input formats

* Matlab column vector containing the signal data. It is turned into a `sig.data` object where the first dimension is assigned to the `'sample'` dimension.
* `sig.data` object

# Options

* `sig.Signal(`...`,'Name',`_n_`)` indicates the name _n_ of the type of data (`yname` property). Default value: `'Signal'`.
* `sig.Signal(`...`,'Unit',`_u_`)` indicates the unit _u_ of the data (`yunit` property). Default value: `''`.
* `sig.Signal(`...`,'XName',`_n_`)` indicates the name _n_ of the abscissa axis. Default value: `''`.
* `sig.Signal(`...`,'XUnit',`_u_`)` indicates the unit _u_ of the abscissa axis. Default value: `''`.
* `sig.Signal(`...`,'Xstart',`_s_`)`: `xstart` property
* `sig.Signal(`...`,'Xsampling',`_s_`)`: `xsampling` property
* `sig.Signal(`...`,'Xdata',`_d_`)`: `xunsampled` property
* `sig.Signal(`...`,'Sstart',`_s_`)`: `sstart` property
* `sig.Signal(`...`,'Send',`_e_`)`: `send` property
* `sig.Signal(`...`,'Srate',`_f_`)` indicates the sampling rate _f_ (`srate` property).
* `sig.Signal(`...`,'Ssize',`_s_`)`: `ssize` property
* `sig.Signal(`...`,'Frate',`_f_`)`: `frate` property
* `sig.Signal(`...`,'flength',`_l_`)`: `flength` property
* `sig.Signal(`...`,'FbChannels',`_c_`)`: `fbchannels` property

# Properties

* `yname`: a name describing the type of data
* `yunit`: the unit of the data
* `Ydata`: the actual data
* `label`
* `Xaxis`: the abscissa axis. It is a `sig.axis` object controlled by the options `'Xname'`, `'XUnit'`, `'Xstart'` and `'Xsampling'`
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
* `date`: date of creation of the object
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