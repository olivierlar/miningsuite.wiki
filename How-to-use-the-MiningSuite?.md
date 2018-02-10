# Requirements

The _MiningSuite_ requires _Matlab_ 7.6 (r2008a) or newer versions. However version 8.2 (r2013b) or newer is strongly recommended, because _MiningSuite_ easily crashes on previous versions.

The _MiningSuite_ also requires that the _Signal Processing Toolbox_, one of the optional sub-packages of _Matlab_, be properly installed. But actually, a certain number of operators can adapt to the absence of this toolbox, and can produce more or less reliable results. But for serious use of the _MiningSuite_, we strongly recommend a proper installation of the _Signal Processing Toolbox_.

# Installation

Download the latest public version of MiningSuite, available in the [Releases](https://github.com/olivierlar/miningsuite/releases) section of the wiki home page.

To use the toolbox, simply add the downloaded folder _miningsuite-[ver]_ (where _[ver]_ is the version number) to your _Matlab_ path. [(Here is how to do that)](https://fr.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)

The list of operators available in the _MiningSuite_, stored in file `Contents.m`, can also be displayed by typing **`help miningsuite-`_[ver]_** (where _[ver]_ is the version number) in _Matlab_.

If you prefer, you can rename the downloaded folder _miningsuite-[ver]_ to simply _miningsuite_. (Don't forget to update the path in Matlab.) In that way, you can simply write **`help miningsuite`**

We plan to make short documentation for each operator available using the same `help` command. (For instance, 
**`help sig.signal`**) For the moment, you can access the documentation [online](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite).

# Basic syntax

The _MiningSuite_ is decomposed into a certain number of packages (_SigMinr_, _AudMinr_, etc.) and in order to call an operator of a given package, you need to specify its corresponding package by adding the proper prefix.

For instance `sig.signal` is an operator from the _SigMinr_ package, as indicated by the prefix **`sig.`**

Each operator is related to a particular data type: for instance, `sig.signal` is related to the loading, transformation and display of signals. A signal, let's say a WAV file of name mysong.wav, can be loaded simply by writing the command:
```
sig.signal('mysong.wav')
```

The extension of the file should be indicated explicitly. `sig.signal('mysong')` would return an error.

## Options

Operations and options to be applied are indicated by particular keywords, expressed as arguments of the functions. 

For instance, the waveform can be centered using the `'Center'` keyword:
```
sig.signal('mysong.wav','Center')
```
which is equivalent to any of these parameters:
```
sig.signal('mysong.wav','Center','yes')
sig.signal('mysong.wav','Center','on')
sig.signal('mysong.wav','Center', 1)
```
whereas the opposite set of parameters
```
sig.signal('mysong.wav','Center','no')
sig.signal('mysong.wav','Center','off')
sig.signal('mysong.wav','Center',0)
```
are not necessary in the case of the `'Center'` options as it is toggle off by default in `sig.signal`.

It should be noted also that keywords are not case-sensitive:
```
sig.signal('mysong.wav','center','YES')
```

Other options accept numerical particular parameters. For instance, a signal can be resampled to any sampling rate, which is indicated by a value in Hertz (Hz.) indicated after the `'Sampling'` keyword. For instance, to resample at 11025 Hz., we just write:
```
sig.signal('mysong.wav','Sampling',11025)
```

Finally the different options can be combined in one single command line:
```
sig.signal('mysong.wav','Center','Sampling',11025)
```

## Batch analysis

Folder of files can be analyzed in exactly the same way. For that, the file name, which was initially the first argument of the functions, can be replaced by the `'Folder'` keyword. A folder of files can be loaded like this:
```
sig.signal('Folder')
```

Each file in the folder is considered. For the moment, only audio file reading capabilities offered by Matlab's in-house `audioread` function are taken into account. Any file that cannot be processed is further ignored.

Subfolders can be analyzed recursively as well, using the `'Folders'` keyword:
```
sig.signal('Folders')
```

## Output

After entering one command, such as
```
sig.signal('mysong.wav')
```
the computation is carried out, and when it is completed, a text is written in the Command Window:
> The audio is displayed in Figure 1.

And a graphical representation of the result is displayed in the figure.

The execution of the command and the display of the result can be avoided, if necessary, by adding a semi-colon at the end of the command:
```
sig.signal('mysong.wav');
```

# Pipeline

The result of one operation can be used for subsequent operations. For that purpose, it is better to store each result in a variable. 

For instance, the loaded waveform can be stored in one variable `a`:
```
a = sig.signal('mysong.wav');
```

The actual output is stored in an object, hidden by default to the users, which contains all the information related to the data, such as the numerical values of the waveform amplitudes, the temporal dates of the bins, the sampling rate, the name of the file, etc. In this way we avoid the traditional interface in Matlab, not quite user-friendly in this respect, were results are directly displayed in the Command Window by a huge list of numbers.

Then the spectrum, for instance, related to the audio waveform can be computed by calling the function `sig.spectrum` using simply variable `a` as argument:
```
s = sig.spectrum(a)
```

In this way, all the information necessary for the computation of the spectrum can be retrieved from the hidden object, associated to the variable `a`, that contains the complex encapsulated data.

Alternatively, the spectrum can be directly computed from a given audio file by indicating the file name as argument of the `sig.spectrum` function:
```
s = sig.spectrum('mysong.wav')
```

If we now analyze a folder of file, using the `'Folder'` keyword, the results related to each file is displayed in a different figure. However, the actual output is stored in one single object, that contains the information related to all the different audio files.

## Successive operations on one same data format

When some data has been computed on a given format, let's say a signal is loaded using `sig.signal`:
```
a = sig.signal('mysong.wav');
```

it is possible to apply options related to that format in one or several subsequent step(s). For instance, we can center the waveform in a second step:
```
a = sig.signal(a,'Center');
```
which could more efficiently be written in one single line:
```
a = sig.signal('mysong.wav','Center');
```

## 'Mix' option

By default, when calling `sig.signal` on a multi-channel file (such as a stereo audio file), the channels are considered separately in parallel. The `'Mix'` option in `sig.signal` forces the channels to be summed together.

All other operators also accept the `'Mix'` option. If they are called with a file name as first input, the channels are first summed together. For instance:
```
sig.spectrum('ragtime.wav','Mix')
```

# Advanced use

Besides the graphical representation of the results, you can access the data in traditional Matlab formats (arrays, matrices, etc.). This is explained in the [advanced use](https://github.com/olivierlar/miningsuite/wiki/Advanced-use) page.

# Guided Tour

The [Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour) offers a panorama of the capabilities offered in the _MiningSuite_.