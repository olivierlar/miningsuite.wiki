Duration (in s.) of each successive event. It is computed by detecting the attack and decay phases of each event and by taking the portion of the curve between the onset and offset times that is over 40% of the maximum of the amplitude between the attack and decay times (Peeters, 2004).

# Flowchart interconnections

`aud.duration` accepts as input data type either:
* event detection curves (resulting from `aud.events`), already including peaks or not,
* and all the input data accepted by `aud.events`.  In this case `aud.events` is called with the `'Filter'` method.

`aud.events` is normalized using the `'Normal'` option set to `'AcrossSegments'`.

Some options in `aud.events` can be controlled:
* `aud.duration(..., 'Spectro')` uses the `'Spectro'` method instead of the default `'Filter'`.
* `aud.duration(..., 'Down', `_r_`)` controls the `'Down'` option in `aud.events`.
* `aud.duration(..., 'CutOff', `_f_`)` controls the `'CutOff'` option in `aud.events`.
* `aud.duration(..., 'Single')` toggles on the `'Single'` option in `aud.events`.
* `aud.duration(..., 'LogCurve')` toggles on the `'Log'` option in `aud.events`.
   * `aud.duration(..., 'MinLog', `_ml_`)` controls the `'MinLog'` option in `aud.events`.
* `aud.duration(..., 'Contrast', `_c_`)` controls the `'Contrast'` option in `aud.events`.
* `aud.duration(..., 'PreSilence')` toggles on the `'PreSilence'` option in `aud.events`.
* `aud.duration(..., 'PostSilence')` toggles on the `'PostSilence'` option in `aud.events`.
* `aud.duration(..., 'Attacks', `_meth_`)` controls the `'Attacks'` option in `aud.events`.

`aud.duration ` returns several outputs:
* the duration and
* the event detection curve returned by mirevents, including the detected events and the attack phases.