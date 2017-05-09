# First Steps

Download the latest public version of MiningSuite, available in the [Release](https://github.com/olivierlar/miningsuite/wiki#releases) section of the wiki home page.

The _MiningSuite_ requires _Matlab_ 7.6 (r2008a) or newer versions. However version 8.2 (r2013b) or newer is strongly recommended, because _MiningSuite_ easily crashes on previous versions.

The _MiningSuite_ also requires that the _Signal Processing Toolbox_, one of the optional sub-packages of _Matlab_, be properly installed. But actually, a certain number of operators can adapt to the absence of this toolbox, and can produce more or less reliable results. But for serious use of the _MiningSuite_, we strongly recommend a proper installation of the _Signal Processing Toolbox_.

To use the toolbox, simply add the folder `miningsuite` to your _Matlab_ path.

The list of operators available in the _MiningSuite_, stored in file `Contents.m`, can also be displayed by typing **`help miningsuite`** in _Matlab_.

A short documentation for each operator is available using the same `help` command. For instance, type:
**`help sig.input`**

# Basic Syntax

The _MiningSuite_ is decomposed into a certain number of packages (_SigMinr_, _AudMinr_, etc.) and in order to call an operator of a given package, you need to specify its corresponding package by adding the proper prefix.

For instance `sig.input` is an operator from the _SigMinr_ package, as indicated by the prefix **`sig.`**

Each operator is related to a particular data type: for instance, `sig.input` is related to the loading, transformation and display of signals. A signal, let's say a WAV file of name mysong.wav, can be loaded simply by writing the command:
**`sig.input('mysong.wav')`**

The extension of the file should be indicated explicitly. `sig.input('mysong')` would return an error.

Operations and options to be applied are indicated by particular keywords, expressed as arguments of the functions. 

For instance, the waveform can be centered using the `'Center'` keyword:
**`sig.input('mysong.wav','Center')`**
which is equivalent to any of these parameters:
**`sig.input('mysong.wav','Center','yes')`**
**`sig.input('mysong.wav','Center','on')`**
**`sig.input('mysong.wav','Center', 1)`**
whereas the opposite set of parameters
**`sig.input('mysong.wav','Center','no')`**
**`sig.input('mysong.wav','Center','off')`**
**`sig.input('mysong.wav','Center',0)`**
are not necessary in the case of the `'Center'` options as it is toggle off by default in `sig.input`.

It should be noted also that keywords are not case-sensitive:
**`sig.input('mysong.wav','center','YES')`**

Other options accept numerical particular parameters. For instance, a signal can be resampled to any sampling rate, which is indicated by a value in Hertz (Hz.) indicated after the `’Sampling’` keyword. For instance, to resample at 11025 Hz., we just write:
**`sig.input('mysong.wav','Sampling',11025)`**

Finally the different options can be combined in one single command line:
**`sig.input('mysong.wav','Center','Sampling',11025)`**

# Batch Analysis

Folder of files can be analyzed in exactly the same way. For that, the file name, which was initially the first argument of the functions, can be replaced by the `’Folder’` keyword. A folder of files can be loaded like this:
**`sig.input(‘Folder’)`**

Each file in the folder is considered. For the moment, only audio file reading capabilities offered by Matlab’s in-house `audio read` function are taken into account. Any file that cannot be processed is further ignored.

Subfolders can be analyzed recursively as well, using the `‘Folders’` keyword:
**`sig.input(‘Folders’)`**

# Guided Tour

The [Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour) offers a panorama of the capabilities offered in the _MiningSuite_.