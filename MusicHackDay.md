# Requirements

The _MiningSuite_ requires _Matlab_ 7.6 (r2008a) or newer versions. However version 8.2 (r2013b) or newer is strongly recommended, because _MiningSuite_ easily crashes on previous versions. The _MiningSuite_ also requires that the _Signal Processing Toolbox_, one of the optional sub-packages of _Matlab_, be properly installed. But actually, a certain number of operators can adapt to the absence of this toolbox, and can produce more or less reliable results. But for serious use of the _MiningSuite_, we strongly recommend a proper installation of the _Signal Processing Toolbox_.

If you are student or employee at the University of Oslo, you can [directly access a suitable version of Matlab from your browser](https://kiosk.uio.no).

# Installation

Download the latest public version of MiningSuite, available in the [Releases](https://github.com/olivierlar/miningsuite/releases) section of the wiki home page.

To use the toolbox, simply add the downloaded folder _miningsuite-[ver]_ (where _[ver]_ is the version number) to your _Matlab_ path. [(Here is how to do that)](https://fr.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)

The list of operators available in the _MiningSuite_, stored in file `Contents.m`, can also be displayed by typing **`help miningsuite-`_[ver]_** (where _[ver]_ is the version number) in _Matlab_.

If you prefer, you can rename the downloaded folder _miningsuite-[ver]_ to simply _miningsuite_. (Don't forget to update the path in Matlab.) In that way, you can simply write **`help miningsuite`**

We plan to make short documentation for each operator available using the same `help` command. (For instance, 
**`help sig.signal`**) For the moment, you can access the documentation [online](https://github.com/olivierlar/miningsuite/wiki/Overview-of-operators-in-MiningSuite).