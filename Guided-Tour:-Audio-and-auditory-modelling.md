This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

First of all, familiarise yourself with the general capabilities of the MiningSuite for signal processing by checking the [Guided Tour on Signal Processing](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Signal-processing).

# Specialization of general-purpose signal processing operators to auditory modeling

Four general-purpose signal processing operators available in SigMinr are specialised in AudMinr by integrating auditory models:

* whereas [`sig.filterbank`](https://github.com/olivierlar/miningsuite/wiki/sig.filterbank) provides the general mechanisms for filterbank decomposition, and requires to specify filterbank specifications:
```
sig.filterbank('ragtime.wav','CutOff',[-Inf,500,Inf])
```
[`aud.filterbank`](https://github.com/olivierlar/miningsuite/wiki/aud.filterbank) includes in particular a Gammatone filterbank model that can be used with its default parameters:
```
aud.filterbank('ragtime.wav')
```

* whereas [`sig.envelope`](https://github.com/olivierlar/miningsuite/wiki/sig.envelope) provides the general mechanisms for envelope extraction, [`aud.envelope`](https://github.com/olivierlar/miningsuite/wiki/aud.envelope) includes a modelling of human perception.

* whereas [`sig.spectrum`](https://github.com/olivierlar/miningsuite/wiki/sig.spectrum) provides the general mechanisms for spectrum decomposition, [`aud.spectrum`](https://github.com/olivierlar/miningsuite/wiki/aud.spectrum) includes auditory models, for instance:
```
aud.spectrum('ragtime.wav','Terhardt','Mel')
```

* whereas [`sig.flux`](https://github.com/olivierlar/miningsuite/wiki/sig.flux) provides the general mechanisms for flux computation, [`aud.flux`](https://github.com/olivierlar/miningsuite/wiki/aud.flux) includes an auditory model called 'SubBand':
```
aud.flux('ragtime.wav','SubBand')
```

# Specific auditory descriptions

Other operators specific to audio descriptions are included in AudMinr. Check the full list [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite).

# Music specialization

Some of the operators in AudMinr are further specialized for music analysis in MusMinr. To get an overview, please check the [Guided Tour on Audio based music analysis](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Audio-based-music-analysis).

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).