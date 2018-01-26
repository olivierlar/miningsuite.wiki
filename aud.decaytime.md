The decay phase detected using the `'Decays'` option in `aud.events` can offer some timbral characterizations. One simple way of describing the decay phase consists in estimating its temporal duration.

# Flowchart interconnections

`aud.decaytime` accepts as input data type either:
* event detection curves (resulting from `aud.events`), already including peaks or not,
* and all the input data accepted by `aud.events`.

`aud.events` is normalized using the `'Normal'` option set to `'AcrossSegments'`.

Some options in `aud.events` can be controlled:
* `aud.decaytime(..., 'Filter')` uses the `'Filter'` method instead of the default `'Spectro'`.
   * `aud.decaytime(..., 'Down', `_r_`)` controls the `'Down'` option in `aud.events`.
   * `aud.decaytime(..., 'CutOff', `_f_`)` controls the `'CutOff'` option in `aud.events`.
* `aud.decaytime(..., 'Single')` toggles on the `'Single'` option in `aud.events`.
* `aud.decaytime(..., 'LogCurve')` toggles on the `'Log'` option in `aud.events`.
   * `aud.decaytime(..., 'MinLog', `_ml_`)` controls the `'MinLog'` option in `aud.events`.
* `aud.decaytime(..., 'Contrast', `_c_`)` controls the `'Contrast'` option in `aud.events`.
* `aud.decaytime(..., 'PreSilence')` toggles on the `'PreSilence'` option in `aud.events`.
* `aud.decaytime(..., 'PostSilence')` toggles on the `'PostSilence'` option in `aud.events`.

`aud.decaytime ` returns several outputs:
* the decay time itself and
* the event detection curve returned by mirevents, including the detected events and the attack phases.

# Options

* `aud.decaytime(..., `_scale_`)` specifies the output scale, linear or logarithmic. Possible values for _scale_ are:
   * _scale_ = `'Lin'` returns the duration in a linear scale (in seconds). (Default choice)
   * _scale_ = `'Log'` returns the duration in a log scale (Krimphoff et al., 1994).