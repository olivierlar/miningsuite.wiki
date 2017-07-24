* A signal _a_ can be segmented manually, based on temporal position directly given by the user, in the form:
```
sg=sig.segment(a,v)
```
where _v_ is an array of numbers corresponding to time positions in seconds.

* A signal _a_ can be segmented using the output _p_ of a peak picking from data resulting from _a_ itself, using the following syntax:
```
sg=sig.segment(a,p)
```

If _p_ is a frame-decomposed scalar curve, the audio waveform _a_ will be segmented at the middle of each frame containing a peak.

* Automated segmentation methods are provided as well, that can be called using the syntax:
```
sg = sig.segment(a, m)
```
where _m_ is the name of one of the following segmentation methods: ‘Novelty’ (default, cf. sig.novelty), ‘HCDF’ (cf. sig.hcdf) or ‘RMS’ (cf. sig.rms).

sig.segment accepts uniquely as main input a sig.signal objects not frame-decomposed, not channel decomposed, and not already segmented. Alternatively, file name or the ‘Folder’ keyword can be used as well.
The first argument of the sig.segment function is the audio file that needs to be segmented. It is possible for instance to compute the segmentation curve using a downsampled version of the signal and to perform the actual segmentation using the original audio file.

## Further analysis of segmented waveform

The output can be sent to any further analysis, for instance:
```
sp = sig.spectrum(sg, ‘dB’)
```