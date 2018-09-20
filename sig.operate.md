# Description

`sig.operate` performs the techniques underlying the _MiningSuite_, such as efficient memory management, in a transparent way. It is internally called by all operators available to users in _SigMinr_, _AudMinr_, _VocMinr_ and audio-based approaches in _MusMinr_.

# Syntax
_out_ `= operate(`_pack_`,`_name_`,`_options_`,`_init_`,`_main_`,`_after_`,`_argin_`,`_combine_`,`_extensive_`)`, where:
* _pack_ is the package name (`'sig'` for _SigMinr_, etc.)
* _name_ is the operator name (`'signal'` for `sig.signal`)
* _init_ is the handle to the initialiser routine (cf. below)
* _main_ is the handle to the main routine (cf. below)
* _after_ is the handle to the post-processing routine (cf. below)
* _argin_ is the variable-length input argument list when calling the operator. Usually when calling `sig.operate`, this argument is set to `varargin`.
* _combine_ is an optional argument (set by default to `'no'` that indicates how results on successive chunks are combine together.
* _extensive_ is an optional argument (set by default to 0) that indicates whether the operator is extensive.

# Usage

The main routine of any signal processing operator for the _MiningSuite_ basically consists only of a call to `sig.operate`.

For instance `sig.signal`:
```
function varargout = signal(varargin)

varargout = sig.operate('sig',...
                        'signal',...
                        sig.signal.options,...
                        sig.Signal.initmethod,...
                        sig.Signal.mainmethod,...
                        sig.Signal.aftermethod,...
                        varargin,...
                        'concat_sample');
```

# How it works

* `sig.operate` first parses the arguments in the call,
* then it creates a data flow design:
   * starts with implicit data flow (_init_) 
   * continues with _main_ routine
   * terminate with post processing routine (_after_)

# _init_: implicit data flow deployment

The _init_ function needs to be of the form:
```
function [y,type] = init(x,option)
```
where:
* `x` is the first (and main) input argument when calling the operator: it is either a file name, a `sig.design` object representing another operation, or a `sig.data` object containing the result of another operation
* `option` is the structure array that contains all the option settings, as specified when calling the operator
* `y` is the result of the data flow deployment: it is either a `sig.design` object representing the deployed data flow, or a `sig.data` object containing the result of the _init_ operation
* `type` indicates the type of the operator output