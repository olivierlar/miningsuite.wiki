One particular structural description related to the temporal succession of moments, each characterized by particular musical properties. The novelty curve represents the probability along time of the presence of transitions between successive states, indicated by peaks, as well as their relative importance, indicated by the peak heights.

Some parameters related to sig.simatrix are accessible in sig.novelty:
* ‘Distance’, 
* ‘Similarity’ (set here by default to ‘exponential’), 
* ‘Width’ (can also be called ‘KernelSize’ or ‘Kernel’), with the default value here set to Inf.
* ‘Horizontal’ and ‘TimeLag’ can be toggled on (both toggled off in the multi-granular strategy; in the kernel-based approach, the ‘TimeLag’ representation is chosen by default).

sig.novelty usually accepts either:
* sig.simatrix objects,
* sig.Spectrum frame-decomposed objects,
* sig.signal objects (same as for sig.simatrix).
* file name or the ‘Folder’ keyword: same behavior than for miraudio objects;
* sig.Autocor frame-decomposed objects;
* sig.Cepstrum frame-decomposed objects;
* aud.MFCC frame-decomposed objects;
* mus.Chromagram frame-decomposed objects;
* mus.Keystrength frame-decomposed objects.

sig.novelty can return several outputs:
* the novelty curve itself, and
* the similarity matrix (mirsimatrix), horizontal.

Novelty is computed by comparing – through cross-correlation – local configurations along the diagonal of the similarity matrix with an ideal Gaussian checkerboard kernel (Foote & Cooper, 2003).

This method is dependent on the kernel size, focusing hence on a single level of granularity. The kernel size is expressed in number of samples in the similarity matrix. A kernel size of N means that it covers N rows and N columns in the similarity matrix.

# Post-processing operation

* sig.novelty(..., 'Normal’, n) toggles on/off the normalization of the novelty curve between the values 0 and 1. Toggled on by default.