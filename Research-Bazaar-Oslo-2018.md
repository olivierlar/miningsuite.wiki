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

# Sig.Minr, Part I

## sig.spectrum

```
sig.spectrum('test.wav','Min',10,'Max',100)
```

## sig.frame

```
f = sig.frame('test.wav','FrameSize',1,'Hop',.5)
sig.spectrum(f,'Max',1000)
sig.spectrum('test.wav','Max',1000,'Frame') 
sig.spectrum('test.wav','Max',1000,'Frame','FrameSize',1,'Hop',.5)
```

## sig.autocor

```
sig.autocor('test.wav')
sig.autocor('test.wav','Min',.1,'Max',.5)
sig.autocor('test.wav','Freq')
```

## sig.flux

```
s = sig.spectrum('test.wav','Frame')
sig.flux(s)
sig.flux('test.wav')
a = sig.autocor('test.wav','Frame')
sig.flux(a)
sig.flux(s,'Dist','Euclidean')
sig.flux(s,'Dist','City')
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
sig.peaks(e,'Contrast',.1)
```