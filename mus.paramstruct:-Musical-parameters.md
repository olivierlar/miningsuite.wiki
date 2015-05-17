`mus.paramstruct(`_options_`)` returns a structure defining all the musical parameters used in the analysis, and their relationships. This structure is an object of the class [`seq.paramstruct`](https://github.com/olivierlar/miningsuite/wiki/seq.paramstruct:-parametric-structure). _options_ is a structure containing various options with their chosen parameter.

The parametric structure is called `'music'`, and contains the following fields:
- `chro`: chromatic pitch value, in MIDIcent.
	- `chro.general`: chromatic pitch class, i.e., chro modulo 12. It is a generalisation (class `seq.paramgeneral`) of `chro`. This field is omitted if _options_`.mod12` is turned off.
	- `chro.inter`: chromatic inter pitch interval (class `seq.paraminter`).
		- `chro.inter.general`: chromatic inter pitch interval class, i.e., modulo 12. It is a generalisation (class `seq.paramgeneral`) of `chro.inter`. This field is omitted if _options_`.mod12` is turned off.
		- `chro.inter.general(2)`: gross contour, i.e., sign of chro.inter. It is a generalisation (class `seq.paramgeneral`) of `chro.inter`. This field is omitted if _options_`.contour` is turned off.

- `dia`: diatonic pitch value. It is composed of three fields: `letter`, `accident` and `octave`.
	- `dia.inter`: diatonic inter pitch interval (class `seq.paraminter`). It is composed of two fields: `number` and `quality`.

- `ons`: onset time value in seconds.
	- `ons.inter`: inter onset interval (class `seq.paraminter`).

- `off`: offset time value in seconds. (under construction)

- `freq`: the pitch value in Hz from audio representation (under construction)