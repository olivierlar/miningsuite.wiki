# Description

`sig.operate` performs the techniques underlying the signal processing operations in _MiningSuite_, such as efficient memory management, in a transparent way. It is internally called by all operators available to users in _SigMinr_, _AudMinr_, _VocMinr_ and audio-based approaches in _MusMinr_.

# Syntax
_out_ `= operate(`_pack_`,`_name_`,`_optionsAvailable_`,`_init_`,`_main_`,`_after_`,`_argin_`,`_combine_`,`_extensive_`,`_variable_options_`)`, where:
* _pack_ is the package name (`'sig'` for _SigMinr_, etc.)
* _name_ is the operator name (`'signal'` for `sig.signal`)
* [_optionsAvailable_ is the structure array that contains all the default option settings defined by the operator](https://github.com/olivierlar/miningsuite/wiki/sig.options)
* [_init_ is the handle to the initialiser routine](https://github.com/olivierlar/miningsuite/wiki/sig.operate#init-implicit-data-flow-deployment)
* [_main_ is the handle to the main routine](https://github.com/olivierlar/miningsuite/wiki/sig.operate/_edit#main-main-routine)
* [_after_ is the handle to the post-processing routine](https://github.com/olivierlar/miningsuite/wiki/sig.operate/_edit#after-post-processing-routine)
* _argin_ is the variable-length input argument list when calling the operator. Usually when calling `sig.operate`, this argument is set to `varargin`.
* _combine_ is an optional argument (set by default to `'no'` that indicates how results on successive chunks are combine together.
* _extensive_ is an optional argument (set by default to 0) that indicates whether the operator is extensive.
* _variable_options_ is an optional argument (set by default to 0) that indicates whether options may be allowed to change while calling the `main` routine.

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

* `sig.operate` first parses the arguments in the call and calls [`sig.options`](https://github.com/olivierlar/miningsuite/wiki/sig.options), which construct the _optionsChosen_ structure array containing the specific option choices, based on the _optionsAvailable_ structure array and on the arguments given when calling the operator
* then it creates a data flow design:
   * starts with implicit data flow (_init_) 
   * continues with _main_ routine
   * terminate with post processing routine (_after_)

# _init_: implicit data flow deployment

The _init_ function needs to be of the form:
`function [`_out_`,`_type_`] = init(`_in_`,`_optionsChosen_`)`
where:
* _in_ is the first (and main) input argument when calling the operator: it is either a file name, a `sig.design` object representing another operation, or a [`sig.data`](https://github.com/olivierlar/miningsuite/wiki/sig.data) object containing the result of another operation
* _optionsChosen_ is the structure array that contains all the option settings, as specified when calling the operator
* _out_ is the result of the data flow deployment: it is either a `sig.design` object representing the deployed data flow, or a [`sig.data`](https://github.com/olivierlar/miningsuite/wiki/sig.data) object containing the result of the _init_ operation
* _type_ indicates the type of the operator output

If the operator needs to adapt to the `'Frame'` operation, the following code can be added to the _init_ routine:
```
if optionsChosen.frame
    in = sig.frame(in,'FrameSize', optionsChosen.fsize.value, optionsChosen.fsize.unit,...
                      'FrameHop', optionsChosen.fhop.value, optionsChosen.fhop.unit);
end
```

It is possible to forbid chunk decomposition by using this command:
```
out.nochunk = 1;
```

## Examples

`sig.signal` _init_ routine does not do anything except indicating the type of the output:
```
function [x,type] = init(x,option)
    type = 'sig.Signal';
end
```

`sig.rms` _init_ routine triggers the frame decomposition, if necessary, and forbid chunk decomposition in particular cases:
```
function [x,type] = init(x,option)
    if option.frame
        x = sig.frame(x,'FrameSize',option.fsize.value,option.fsize.unit,...
                        'FrameHop',option.fhop.value,option.fhop.unit);
    end
    if isa(x,'sig.design') && option.median && ~option.frame
        x.nochunk = 1;
    end
    type = 'sig.Signal';
end
```

`and.brightness` _init_ routine triggers the frame decomposition, if necessary, and request the computation of `sig.spectrum` as a preliminary to the _main_ routine:
```
function [x type] = init(x,option)
    if x.istype('sig.Signal')
        if option.frame
            x = sig.frame(x,'FrameSize',option.fsize.value,option.fsize.unit,...
                          'FrameHop',option.fhop.value,option.fhop.unit);
        end
        x = sig.spectrum(x);   
    end
    type = 'sig.Signal';
end
```

# _main_: main routine

The _main_ function needs to be of the form `function `_out_` = main(`_in_`, `_optionsChosen_`)`
where:
* _in_ is the output of the _init_ routine. It is actually represented as a cell array, in case the _init_ output is composed of several objects. If one only object is expected, it can be accessed as `in{1}`, and so on.
* _optionsChosen_ is the structure array that contains all the option settings, as specified when calling the operator
* _out_ is the output of the _main_ routine: it is a cell array containing one or several [`sig.data`](https://github.com/olivierlar/miningsuite/wiki/sig.data) objects.

## Examples

The main routine of `sig.signal` is empty:
```
function out = main(x,option)
    out = x;
end
```

The main routine of `sig.rms` performs the actual operation and returns the result as a [`sig.Signal`](https://github.com/olivierlar/miningsuite/wiki/sig.Signal-(class)) object:
```
function out = main(in,option)
    x = in{1};
    if ~strcmpi(x.yname,'RMS')
        [d,Sstart,Send] = sig.compute(@routine,x.Ydata,x.Sstart,x.Send,option.median);
        x = sig.Signal(d,'Name','RMS','Deframe',x,...
                       'FbChannels',x.fbchannels);
    end
    out = {x};
end
```

Cf. [`sig.compute`](https://github.com/olivierlar/miningsuite/wiki/sig.compute)

Same for `and.brightness`:
```
function out = main(in,option)
    x = in{1};
    if ~strcmpi(x.yname,'Brightness')
        res = sig.compute(@routine,x.Ydata,x.xdata,option.cutoff);
        x = sig.Signal(res,'Name','Brightness',...
                       'Srate',x.Srate,'Sstart',x.Sstart,'Send',x.Send,...
                       'Ssize',x.Ssize,'FbChannels',x.fbchannels);
    end
    out = {x};
end
```

# _after_: post-processing routine

The _after_ function needs to be of the form `function `_out_` = after(`_in_`,`_option_`)`
where:
* _in_ is the output of the _main_ routine. It is actually represented as a cell array. If one only object is expected, it can be accessed as `in{1}`, and so on.
* _optionsChosen_ is the structure array that contains all the option settings, as specified when calling the operator
* _out_ is the output of the _after_ routine: it is a cell array containing one or several [`sig.data`](https://github.com/olivierlar/miningsuite/wiki/sig.data) objects.

## Examples

`aud.brightness` does not have any post-processing routine:
```
function x = after(x,option)
end
```

`sig.signal` offers a large range of post-processing options:
```
function out = after(obj,option)
    if iscell(obj)
        obj = obj{1};
    end
    if option.channel
        obj = obj.channel(option.channel);
    end
    if option.freqband
        [obj,obj.fbchannels] = obj.channel(option.freqband,'freqband',obj.fbchannels);
    end
    if option.center
        obj = obj.center('sample');
    end
    if option.detrend
        obj = obj.detrend(option.detrend);
    end
    if option.sampling
        obj = obj.resample(option.sampling);
    end
    if option.fwr
        obj = obj.fwr();
    end
    if ~isempty(option.extract)
        obj = obj.extract(option.extract,'sample','saxis','Ydata');
    end
    if option.trim
        obj = obj.trim(option.trimwhere,option.trimthreshold);
    end
    if option.frame
        obj = sig.frame(obj,'FrameSize',option.fsize.value,option.fsize.unit,...
                            'FrameHop',option.fhop.value,option.fhop.unit);
    end
    out = {obj};
end
```

`sig.rms` _after_ routine includes a normalisation operation:
```
function out = after(x,option)
    if iscell(x)
        x = x{1};
    end
    if ~option.median
        if find(strcmp('element',x.Ydata.dims))
            dim = 'element';
        else
            dim = 'sample';
        end
        x.Ydata = sig.compute(@routine_norm,x.Ydata,x.Ssize,dim);
    end
    out = {x};
end
```

Cf. [`sig.compute`](https://github.com/olivierlar/miningsuite/wiki/sig.compute)