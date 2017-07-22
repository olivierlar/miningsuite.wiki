Estimates whether the musical excerpt is major or minor. The result is returned as a numerical value between -1 and +1: the closer it is to +1, the more major the given excerpt is predicted to be, the closer the value is to -1, the more minor the excerpt might be.

mus.majorness accepts either:
* mus.Keystrength objects, where peaks have been already extracted or not,
* mus.Chromagram objects,
* sig.Spectrum objects,
* sig.signal objects (same as for mus.key) or
* file name or the ‘Folder’ keyword.

mus.majorness can return several outputs:
* the majorness estimation, and
* the mirkeystrength result used for the computation of majorness.

# Frame decomposition

mus.majorness(..., ‘Frame’, ...) performs first a frame decomposition, with by default a frame length of 1 s and a hop factor of 50% (0.5 s). For the specification of other frame configuration using additional parameters, cf. sig.frame.

# Strategies

* mus.majorness(..., ‘Best’) computes the key strength difference between the best major key (highest key strength value) and the best minor key (lowest key strength value). (default choice)
* mus.majorness(..., ‘Sum’) sums up the key strength differences between all the major keys and their relative minor keys.