Please read first the [Developer Guidelines](https://github.com/olivierlar/miningsuite/wiki/Developer-Guidelines).

# _MiningSuite_ Architecture

The _MiningSuite_ is decomposed into packages related to the different domains of applications. Each package corresponds to a subfolder in the _MiningSuite_ main folder:
* `+sig` for _SigMinr_, containing:
  * the core operators of the _MiningSuite_: [`sig.operate`](https://github.com/olivierlar/miningsuite/wiki/sig.operate), [`sig.options`](https://github.com/olivierlar/miningsuite/wiki/sig.options), [`sig.compute`](https://github.com/olivierlar/miningsuite/wiki/sig.compute), etc.
  * and all classes and operations related to general signal processing:
    * the [`sig.Signal`](https://github.com/olivierlar/miningsuite/wiki/sig.Signal-(class)) and [`sig.data`](https://github.com/olivierlar/miningsuite/wiki/sig.data) classes, etc.
* `+aud` for _AudMinr_, dedicated to auditory modelling
* `+mus` for _MusMinr_, dedicated to music analysis
* `+vid` for _VidMinr_, dedicated to video analysis
* `+phy` for _PhyMinr_, dedicated to physics and motion analysis
* `+seq` for _SeqMinr_, dedicated to sequence analysis
* `+pat` for [_PatMinr_](https://github.com/olivierlar/miningsuite/wiki/PatMinr-Developer-Documentation), dedicated to pattern mining

# Developer documentation of each package:
* [_PatMinr_ Developer documentation](https://github.com/olivierlar/miningsuite/wiki/PatMinr-Developer-Documentation)

# How to add new code in the _MiningSuite_

# WORK IN PROGRESS...