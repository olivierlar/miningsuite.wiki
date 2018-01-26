The attack phase detected using the `'Attacks'` option in `aud.events` can offer some timbral characterizations. One possible way of describing the attack phase consists in estimating its average slope. Values are expressed in the same scale than the original signal, but normalized in time (expressed in seconds).

# Flowchart interconnections

`aud.attackslope` accepts as input data type either:
* event detection curves (resulting from `aud.events`), already including peaks or not,
* and all the input data accepted by `aud.events`.

Some options in `aud.events` can be controlled:
* `aud.attackslope(..., 'Filter')` uses the `'Filter'` method instead of the default `'Spectro'`.
   * `aud.attackslope(..., 'Down', `_r_`)` controls the `'Down'` option in `aud.events`.
   * `aud.attackslope(..., 'CutOff', `_f_`)` controls the `'CutOff'` option in `aud.events`.
* `aud.attackslope(..., 'Single')` toggles on the `'Single'` option in `aud.events`.
* `aud.attackslope(..., 'LogCurve')` toggles on the `'Log'` option in `aud.events`.
   * `aud.attackslope(..., 'MinLog', `_ml_`)` controls the `'MinLog'` option in `aud.events`.
* `aud.attackslope(..., 'Contrast', `_c_`)` controls the `'Contrast'` option in `aud.events`.
* `aud.attackslope(..., 'PreSilence')` toggles on the `'PreSilence'` option in `aud.events`.
* `aud.attackslope(..., 'PostSilence')` toggles on the `'PostSilence'` option in `aud.events`.
* `aud.attackslope(..., 'Attacks', `_meth_`)` controls the `'Attacks'` option in `aud.events`.

`aud.attackslope ` returns several outputs:
* the attack slope itself and
* the event detection curve returned by `aud.events`, including the detected events and the attack phases.

# Options

* `aud.attackslope(..., `_meth_`)` specifies the method for slope estimation. Possible values for _meth_ are:
   * _meth_ = `'Diff'` computes the slope as a ratio between the magnitude difference at the beginning and the ending of the attack period, and the corresponding time difference. (Default choice)
   * _meth_ = `'Gauss'` computes the average of the slope, weighted by a gaussian curve that emphasizes values at the middle of the attack period (similar to Peeters, 2004). 