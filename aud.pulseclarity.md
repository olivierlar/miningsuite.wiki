Estimates the strength of beats, as detected by aud.tempo.

The pulse clarity can be estimated in various ways:
* aud.pulseclarity(..., s) selects a particular heuristic for pulse clarity estimation. Most heuristics are based on the autocorrelation curve computed for tempo estimation (i.e., the second output of mirtempo) (Lartillot, Eerola, Toiviainen, and Fornari, 2008):
  * s = ‘MaxAutocor’ selects the maximum correlation value in the autocorrelation curve (default heuristic).

The event detection curve computed in aud.events can be controlled using the following options:  
* ‘Envelope’ (default) and ‘DiffEnvelope’:
  * with the ‘Method’ set by default to ‘Spectro’, and the 'Freq','Mel','Bark','Cents' selection can be specified, with same default.
  * ‘Method’ can be set to ‘Filter’ as well:
    * with ‘FilterType’ option with same default,
    * with ‘Filterbank’ option set to 20 by default,
    * with ‘FilterbankType’ option set to ‘Scheirer’ by default,
  * Besides ‘Method’: ‘HalfwaveDiff’, ‘Lambda’, ‘Smooth’, ‘Log’ with same default, and ‘Mu’, set by default here to 100.
* ‘SpectralFlux’: with ‘Inc’ with same default, and ‘Median’ and ‘Halfwave’ toggled off by default.
* and ‘Pitch’.

The autocorrelation function performed in aud.autocor can be controlled using the following options: 
* ‘Enhanced’ (toggled off by default; forced to ‘Off’ in ‘MinAutocor’), 
* ‘Resonance’, ‘Min’, ‘Max’ (with same default as in aud.autocor).

Some further options operates as in aud.tempo:
* ‘Sum’,
* ‘Total’ (ignored in ‘MaxAutocor’, ‘MinAutocor‘ and ‘EntropyAutocor’ methods),
* ‘Contrast’: with a default value set to .01,

aud.pulseclarity accepts as input data type either:
* sig.Autocor objects,
* event detection curve (resulting from mirevents), frame-decomposed or not, channel-decomposed or not,
* and all the input data accepted by aud.events.

aud.pulseclarity can return several outputs:
1. the pulse clarity value and
2. the sig.Autocor data that was used for the estimation of pulse clarity.

# Frame Decomposition

aud.pulseclarity(..., ‘Frame’, ...) performs first a frame decomposition, with by default a frame length of 5 s and a hop factor of 10% (0.5 s). For the specification of other frame configuration using additional parameters, cf. the previous mirframe vs. ‘Frame’ section.

# Specialization to music 

Cf. [mus.pulseclarity](https://github.com/olivierlar/miningsuite/wiki/mus.pulseclarity)