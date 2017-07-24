The MiningSuite requires Matlab 7.6 (r2008a) or newer versions. But Matlab 8.2 (r2013b) or newer is strongly recommended, because MiningSuite easily crashes on previous versions. If you use a version older than 8.2, to avoid a Matlab crash, you can try to run mus.init, and when you arrive in debug mode, write in the Command Window: “dbclear all, dbcont”.

The MiningSuite also requires that the Signal Processing Toolbox, one of the optional sub-packages of Matlab, be properly installed. But actually, a certain number of operators can adapt to the absence of this toolbox, and can produce more or less reliable results. But for serious use of the MiningSuite, we strongly recommend a proper installation of the Signal Processing Toolbox.

To use the toolbox, simply add the folder "miningsuite" to your Matlab path.
The list of operators available in the MiningSuite, stored in file Contents.m, can also be displayed by typing "help miningsuite" in Matlab.

A documentation is available in the wiki of the GitHub site of the MiningSuite.
https://github.com/olivierlar/miningsuite/wiki/MiningSuite
