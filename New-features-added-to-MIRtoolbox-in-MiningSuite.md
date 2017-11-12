- Multichannel audio input are not summed together by default, but this summation can be performed in a first step by calling `'Mix'` option on any operator. `'Centre'` option can also be called everywhere.
- There can be several layers of channel decomposition in a given signal. For instance, a stereo waveform can be further decomposed into channels using `sig.filterbank`.
- `sig.filterbank(..., 'Frame')` performs the frame decomposition after the filterbank decomposition. 

Document incomplete. Work in progress...