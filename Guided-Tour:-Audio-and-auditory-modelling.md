This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

First of all, familiarise yourself with the general capabilities of the MiningSuite for signal processing by checking the [Guided Tour on Signal Processing](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Signal-processing).

# mono/stereo

When loading a stereo file:
```
sig.signal('ragtime.wav')
```
We can see the left and right channels separately. Any type of analysis can then be performed on each channel separately:
```
sig.envelope('ragtime.wav')
```
But if you prefer considering the audio file as a simple signal, you can mix altogether the left and right channels into a single mono signal by using the `'Mix'` option:
```
sig.signal('ragtime.wav','Mix')
```
The `'Mix'` option can be used for any command:
```
sig.envelope('ragtime.wav','Mix')
```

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

## aud.pitch

We can extract the fundamental frequency of each sound in the recording by calling `aud.pitch`:
```
aud.pitch('voice.wav','Frame')
```
The algorithms used in `aud.pitch` are currently being improved. We see in the example that there are some spurious high frequencies detected that should not be there. One possible way to remove those high frequencies could be to constrain the frequencies to remain below a given threshold:
```
aud.pitch('voice.wav','Frame','Max',300)
```
Or we can just extract the most dominant pitch in each frame:
``` 
aud.pitch('voice.wav','Frame','Total',1)
```
It is also theoretically possible to detect multiple pitches, for instance in a chord made of several notes played simultaneously:
```
aud.pitch('chord.wav','Frame')
```
But again, please notice that the algorithms need to be improved. For more information about [`aud.pitch`](https://github.com/olivierlar/miningsuite/wiki/aud.pitch), click on the link.

## aud.brightness

One particular timbral quality of sounds is _brightness_, which relates to the relative amount of energy on high frequencies. This can be estimated using `aud.brightness`: 
```
aud.brightness('beethoven.wav','Frame')
```
We can specify the frequency threshold, or _cut-off_, used for the estimation:
```
aud.brightness('beethoven.wav','Frame','CutOff',3000)
```

But again, please notice that the algorithms need to be improved. For more information about [`aud.brightness`](https://github.com/olivierlar/miningsuite/wiki/aud.brightness), click on the link.

## aud.mfcc

There are many ways to describe timbre. One common description of timbre used in computer research is based on so called _Mel-Frequency Cepstral Coefficients_ also simply known as MFCCs. It is somewhat tricky to understand what they really mean, but nevertheless it is a good way to _compare_ different sounds or different frames based on their MFCCs. For instance:
```
aud.mfcc('george.wav','Frame')
```

For more information about [`aud.mfcc`](https://github.com/olivierlar/miningsuite/wiki/aud.mfcc), click on the link.

## aud.events

By looking at the envelope of the signal (using `sig.envelope`, cf. above), we can estimate when each new sound event starts, as they usually correspond to peaks in the curve. Such _event detection curve_ can be performed using [`aud.events`](https://github.com/olivierlar/miningsuite/wiki/aud.events), which uses this type of method, but optimised. For instance:
```
aud.events('voice.wav')
aud.events('test.wav')
```

We can also try to detect the attack phase of each event:
``` 
aud.events('test.wav','Attacks')
```
as well as the decay phase:
``` 
aud.events('test.wav','Decays')
```

We can then characterise these attack and decay phases as they play a role in the timbral characterisation of sounds:
* Duration of the attack and decay phases:
```
aud.attacktime('test.wav')
aud.decaytime('test.wav')
```
* Slope of the phases:
```
aud.attackslope('test.wav')
aud.decayslope('test.wav')
```
* Difference of amplitude at the beginning and end of these phases:
```
aud.attackleap('test.wav')
aud.decayleap('test.wav')
```

More details [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite#audminr-auditory-modelling).

## aud.fluctuation

One way of detecting rhythmical repetitions in an audio recording is based on _fluctuation_.
```
aud.fluctuation('test.wav')
```

We can see the frequency of the different repetitions for different registers, from low frequency (bottom line) to high frequency (top line). We can get a simplified representation by summing all the registers together:
```
aud.fluctuation('test.wav','Summary')
```

For more information about [`aud.fluctuation `](https://github.com/olivierlar/miningsuite/wiki/aud.fluctuation), click on the link.

To learn about the full list of operators available in AudMinr, click [here](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite#audminr-auditory-modelling).

# Music specialization

Some of the operators in AudMinr are further specialized for music analysis in MusMinr. To get an overview, please check the [Guided Tour on Audio based music analysis](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour:-Audio-based-music-analysis).

You can [go back to the _MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).