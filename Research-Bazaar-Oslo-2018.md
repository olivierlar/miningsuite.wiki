# Basic principles

## Syntax

```
sig.signal('test.wav')
sig.signal('test.wav','Extract',1,2)
sig.spectrum('test.wav')
a = sig.signal('test.wav','Extract',1,2)
sig.play(a)
sig.spectrum(a)
```

# SigMinr, Part I

## sig.spectrum

```
sig.spectrum('test.wav','Min',10,'Max',1000)
```

## sig.frame

```
f = sig.frame('test.wav','FrameSize',1,'Hop',0.5)
sig.spectrum(f,'Max',1000)
sig.spectrum('test.wav','Max',1000,'Frame') 
sig.spectrum('test.wav','Max',1000,'Frame','FrameSize',1,'Hop',0.5)
```

## sig.flux

```
s = sig.spectrum('test.wav','Frame')
sig.flux(s)
sig.flux('test.wav')
sig.flux('test.wav','Dist','Euclidean')
sig.flux('test.wav','Dist','City')
```

## sig.rms

```
sig.rms('test.wav')
sig.rms('test.wav','Frame')
```

## sig.envelope

```
e = sig.envelope('test.wav')
sig.play(e)
```

## sig.filterbank

```
f = sig.filterbank('test.wav','CutOff',[-Inf,1000,5000])
sig.play(f)
e = sig.envelope(f)
e = sig.sum(e)
```

## sig.peaks

```
sig.peaks(e)
sig.peaks(e,'Total',1)
sig.peaks(e,'Threshold',.5)
sig.peaks(e,'Contrast',0)
```

## sig.autocor

```
sig.autocor(e)
sig.autocor(e,'Freq')
sig.autocor(e,'Freq','Max',10,'Hz')
```

# Useful general tricks

## 'Folder'

```
sig.spectrum('Folder')
```

## get data

```
a = sig.spectrum('test.wav')
a.getdata
get(a,'Data')
p = sig.peaks(e)
get(p,'PeakPos')
get(p,'PeakVal')
```

## show design

```
f = sig.filterbank('test.wav','CutOff',[-Inf,1000,5000]);
e = sig.envelope(f);
s = sig.sum(e);
p = sig.peaks(s);

p.show
```

## sig.Signal

```
c = rand(100,1)
sig.Signal(c)
sig.Signal(c,'Srate',100)
```

# AudMinr

## mono/stereo

```
sig.signal('ragtime.wav')
sig.envelope('ragtime.wav')
sig.signal('ragtime.wav','Mix')
sig.envelope('ragtime.wav','Mix')
```