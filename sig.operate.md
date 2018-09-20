`sig.operate` performs the techniques underlying the _MiningSuite_, such as efficient memory management, in a transparent way. It is internally called by all operators available to users in _SigMinr_, _AudMinr_, _VocMinr_ and audio-based approaches in _MusMinr_.

Syntax: _out_ `= operate(`_pack_`,`_name_`,`_options_`,`_init_`,`_main_`,`_after_`,`_argin_`,`_combine_`,`_extensive_`)`, where:
* _pack_ is the package name (`'sig'` for _SigMinr_, etc.)
* _name_ is the operator name (`'signal'` for `sig.signal`)
* _init_ is the handle to the initialiser routine (cf. below)
* _main_ is the handle to the main routine (cf. below)
* _after_ is the handle to the post-processing routine (cf. below)
* _argin_ is the variable-length input argument list when calling the operator. Usually when calling `sig.operate`, this argument is set to `varargin`.
* _combine_ is an optional argument (set by default to `'no'` that indicates how results on successive chunks are combine together.
* _extensive_ is an optional argument (set by default to 0) that indicates whether the operator is extensive.

The main routine of any signal processing operator for the _MiningSuite_ basically consists only of a call to `sig.operate`.

For instance `sig.signal`:
```
function varargout = signal(varargin)
varargout = sig.operate('sig','signal',...
                        sig.signal.options,...
                        sig.Signal.initmethod,sig.Signal.mainmethod,...
                        sig.Signal.aftermethod,varargin,'concat_sample');
```