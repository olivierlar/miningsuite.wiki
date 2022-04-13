The MiningSuite is decomposed into packages:

# _SigMinr_: Signal processing

## Operators

### Signal processing

* [`sig.signal`](https://github.com/olivierlar/miningsuite/wiki/sig.signal): signal waveform
* [`sig.frame`](https://github.com/olivierlar/miningsuite/wiki/sig.frame-and-'Frame'-option): frame decomposition
* [`sig.filterbank`](https://github.com/olivierlar/miningsuite/wiki/sig.filterbank): filterbank decomposition
* [`sig.envelope`](https://github.com/olivierlar/miningsuite/wiki/sig.envelope): envelope extraction
* [`sig.spectrum`](https://github.com/olivierlar/miningsuite/wiki/sig.spectrum): spectrum decomposition
* [`sig.cepstrum`](https://github.com/olivierlar/miningsuite/wiki/sig.cepstrum): spectral analysis of spectrum
* [`sig.autocor`](https://github.com/olivierlar/miningsuite/wiki/sig.autocor): autocorrelation function
* [`sig.flux`](https://github.com/olivierlar/miningsuite/wiki/sig.flux): contrast between successive frames
* [`sig.events`](https://github.com/olivierlar/miningsuite/wiki/sig.events): event detection curve
* [`sig.sum`](https://github.com/olivierlar/miningsuite/wiki/sig.sum): channel summation
* [`sig.peaks`](https://github.com/olivierlar/miningsuite/wiki/sig.peaks): peak picking
* [`sig.play`](https://github.com/olivierlar/miningsuite/wiki/sig.play): signal or data sonification
* [`sig.length`](https://github.com/olivierlar/miningsuite/wiki/sig.length): temporal length
* [`sig.rms`](https://github.com/olivierlar/miningsuite/wiki/sig.rms): root mean square
* [`sig.zerocross`](https://github.com/olivierlar/miningsuite/wiki/sig.zerocross): waveform sign change rate
* [`sig.rolloff`](https://github.com/olivierlar/miningsuite/wiki/sig.rolloff): high-frequency ratio

### Statistics

* [`sig.mean`](https://github.com/olivierlar/miningsuite/wiki/sig.mean): average along frames
* [`sig.std`](https://github.com/olivierlar/miningsuite/wiki/sig.std): standard deviation along frames
* [`sig.median`](https://github.com/olivierlar/miningsuite/wiki/sig.median): median along frames
* [`sig.histogram`](https://github.com/olivierlar/miningsuite/wiki/sig.histogram): histogram
* [`sig.centroid`](https://github.com/olivierlar/miningsuite/wiki/sig.centroid): first statistical central moment
* [`sig.spread`](https://github.com/olivierlar/miningsuite/wiki/sig.spread): second statistical central moment
* [`sig.skewness`](https://github.com/olivierlar/miningsuite/wiki/sig.skewness): third statistical central moment
* [`sig.kurtosis`](https://github.com/olivierlar/miningsuite/wiki/sig.kurtosis): fourth statistical central moment
* [`sig.flatness`](https://github.com/olivierlar/miningsuite/wiki/sig.flatness): distribution smoothness/pickiness
* [`sig.entropy`](https://github.com/olivierlar/miningsuite/wiki/sig.entropy): Shannon entropy of distribution

### Structure

* [`sig.segment`](https://github.com/olivierlar/miningsuite/wiki/sig.segment): waveform segmentation
* [`sig.simatrix`](https://github.com/olivierlar/miningsuite/wiki/sig.simatrix): self-similarity matrix
* [`sig.novelty`](https://github.com/olivierlar/miningsuite/wiki/sig.novelty): transition between states

### Sync

* [`sig.sync`](https://github.com/olivierlar/miningsuite/wiki/sig.sync): syncs multiple signals together

## Classes

* [`sig.Signal`](https://github.com/olivierlar/miningsuite/wiki/sig.Signal-(class)): signal waveform
* ...

# _AudMinr_: Auditory modelling

* [`aud.filterbank`](https://github.com/olivierlar/miningsuite/wiki/aud.filterbank): filterbank decomposition
* [`aud.envelope`](https://github.com/olivierlar/miningsuite/wiki/aud.envelope): envelope extraction
* [`aud.spectrum`](https://github.com/olivierlar/miningsuite/wiki/aud.spectrum): spectrum decomposition
* [`aud.flux`](https://github.com/olivierlar/miningsuite/wiki/aud.flux): subband flux
* [`aud.fluctuation`](https://github.com/olivierlar/miningsuite/wiki/aud.fluctuation): rhythmic periodicities along auditory channels
* [`aud.events`](https://github.com/olivierlar/miningsuite/wiki/aud.events): event detection curve
* [`aud.eventdensity`](https://github.com/olivierlar/miningsuite/wiki/aud.eventdensity): average frequency of events
* [`aud.attacktime`](https://github.com/olivierlar/miningsuite/wiki/aud.attacktime): duration of attack phase
* [`aud.attackslope`](https://github.com/olivierlar/miningsuite/wiki/aud.attackslope): slope of attack phase
* [`aud.attackleap`](https://github.com/olivierlar/miningsuite/wiki/aud.attackleap): amplitude of attack phase
* [`aud.decaytime`](https://github.com/olivierlar/miningsuite/wiki/aud.decaytime): duration of decay phase
* [`aud.decayslope`](https://github.com/olivierlar/miningsuite/wiki/aud.decayslope): slope of decay phase
* [`aud.decayleap`](https://github.com/olivierlar/miningsuite/wiki/aud.decayleap): amplitude of decay phase
* [`aud.duration`](https://github.com/olivierlar/miningsuite/wiki/aud.duration): events duration
* [`aud.tempo`](https://github.com/olivierlar/miningsuite/wiki/aud.tempo): temporal periodicity of events
* [`aud.pulseclarity`](https://github.com/olivierlar/miningsuite/wiki/aud.pulseclarity): pulse clarity, beat strength
* [`aud.brightness`](https://github.com/olivierlar/miningsuite/wiki/aud.brightness): high-frequency ratio
* [`aud.mfcc`](https://github.com/olivierlar/miningsuite/wiki/aud.mfcc): Mel-Frequency Cepstral Coefficients
* [`aud.roughness`](https://github.com/olivierlar/miningsuite/wiki/aud.roughness): sensory dissonance
* [`aud.pitch`](https://github.com/olivierlar/miningsuite/wiki/aud.pitch): stable fundamental frequencies

# _MusMinr_: Music analysis

* [`mus.spectrum`](https://github.com/olivierlar/miningsuite/wiki/mus.spectrum): spectrum decomposition
* [`mus.autocor`](https://github.com/olivierlar/miningsuite/wiki/mus.autocor): autocorrelation function
* [`mus.tempo`](https://github.com/olivierlar/miningsuite/wiki/mus.tempo): tempo estimation
* [`mus.pulseclarity`](https://github.com/olivierlar/miningsuite/wiki/mus.pulseclarity): pulse clarity, beat strength
* [`mus.pitch`](https://github.com/olivierlar/miningsuite/wiki/mus.pitch): notes pitch heights
* [`mus.chromagram`](https://github.com/olivierlar/miningsuite/wiki/mus.chromagram): energy distribution along pitches
* [`mus.keystrength`](https://github.com/olivierlar/miningsuite/wiki/mus.keystrength): key candidate scores
* [`mus.key`](https://github.com/olivierlar/miningsuite/wiki/mus.key): tonal center positions and clarity
* [`mus.majorness`](https://github.com/olivierlar/miningsuite/wiki/mus.majorness): major/minor mode clarity
* [`mus.keysom`](https://github.com/olivierlar/miningsuite/wiki/mus.keysom): key self-organizing map projection
* [`mus.tonalcentroid`](https://github.com/olivierlar/miningsuite/wiki/mus.tonalcentroid): projection along circles of fifths and thirds
* [`mus.hcdf`](https://github.com/olivierlar/miningsuite/wiki/mus.hcdf): Harmonic Change Detection Function
* [`mus.score`](https://github.com/olivierlar/miningsuite/wiki/mus.score): symbolic representation and analysis

# _VidMinr_: Video analysis

* [`vid.video`](https://github.com/olivierlar/miningsuite/wiki/vid.video): video processing

# _PhyMinr_: Physics and motion analysis

* [`phy.point`](https://github.com/olivierlar/miningsuite/wiki/phy.point): point trajectory
* [`phy.segment`](https://github.com/olivierlar/miningsuite/wiki/phy.segment): temporal motion of segments
* [`phy.potenergy`](https://github.com/olivierlar/miningsuite/wiki/phy.potenergy): potential energy
* [`phy.sync`](https://github.com/olivierlar/miningsuite/wiki/phy.sync): syncs multiple trajectories (and possibly an audio file) together
* [`phy.pref`](https://github.com/olivierlar/miningsuite/wiki/phy.pref): display preference options

# _PatMinr_: Pattern mining

* [`pat.analyze`](https://github.com/olivierlar/miningsuite/wiki/pat.analyze): pattern analysis of a sequence
