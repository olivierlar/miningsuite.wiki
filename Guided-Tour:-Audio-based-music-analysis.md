This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

First of all, familiarise yourself with the general capabilities of the MiningSuite for signal processing by checking the [Guided Tour on Signal Processing](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Signal-processing).

# Specialization of audio processing operators to music

Five audio processing operators available in AudMinr are specialised in MusMinr for music:

* whereas [`sig.spectrum`](https://github.com/olivierlar/miningsuite/wiki/sig.spectrum) provides the general mechanisms for spectrum decomposition and [`aud.spectrum`](https://github.com/olivierlar/miningsuite/wiki/aud.spectrum) includes auditory models, [`mus.spectrum`](https://github.com/olivierlar/miningsuite/wiki/mus.spectrum) adds two music-related operations:
  * subdivision of the frequency axis into cents: `mus.spectrum('ragtime.wav','Cents')`,
  * when FFT spectrum is computed on envelope curves for tempo extraction, an emphasis on a range of periodicities best adapted for music can be put:
```
e = aud.envelope('ragtime.wav');
mus.spectrum(e,'Resonance','Max',30)
```

* similarly, whereas [`sig.autocor`](https://github.com/olivierlar/miningsuite/wiki/sig.autocor) provides the general mechanisms for autocorrelation function, [`mus.autocor`](https://github.com/olivierlar/miningsuite/wiki/mus.autocor) adds the same music-related operation:
  * when FFT spectrum is computed on envelope curves for tempo extraction, an emphasis on a range of periodicities best adapted for music can be put:
```
mus.autocor(e,'Resonance','Freq')
```

* similarly, whereas [`aud.tempo`](https://github.com/olivierlar/miningsuite/wiki/aud.tempo) and [`aud.pulseclarity`](https://github.com/olivierlar/miningsuite/wiki/aud.pulseclarity) estimate tempo and pulse clarity for general audio applications, [`mus.tempo`](https://github.com/olivierlar/miningsuite/wiki/mus.tempo) and [`mus.pulseclarity`](https://github.com/olivierlar/miningsuite/wiki/mus.pulseclarity) specialize in music by adding the same 'Resonance' emphasis.

* whereas [`and.pitch`](https://github.com/olivierlar/miningsuite/wiki/and.pitch) extracts pitch for general audio applications, [`mus.pitch`](https://github.com/olivierlar/miningsuite/wiki/mus.pitch) specialize in music by representing the results in Cents.

# Specific musical descriptions

Other operators specific to audio descriptions are included in MusMinr. Check the full list [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite).

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).