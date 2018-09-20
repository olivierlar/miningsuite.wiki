# Description

`sig.compute` applies a given routine to the input, and adapts to the type of input. For instance, the input can be a single audio file, or a sets of audio file, and each file might also be decomposed into segments.

# Syntax

_OUT_` = sig.compute(`_routine_`, `_ARG1_`, `_ARG2_`, `etc.`)`
where:
* _routine_ is the function handler to the routine.
* _ARG1_, _ARG2_, etc. are the additional argument(s) given to the _routine_
* _OUT_ is the output variable. There can be several output, of the form:
`[`_OUT1_`,`_OUT2_`, `etc.`] = sig.compute(`_routine_`, `_ARG1_`, `_ARG2_`, `etc.`)`

The _routine_ has to be of the form:

_out_` = `_routine_`(`_arg1_`, `_arg2_`, `etc.`)`

or

`[`_out1_`,`_out2_`, `etc.`] = `_routine_`(`_arg1_`, `_arg2_`, `etc.`)`

with the same number of output variables _out1_, _out2_, etc. than output variables _OUT1_, _OUT2_, etc.

and the same number of input arguments _arg1_, _arg2_, etc. than input arguments _ARG1_, _ARG2_, etc.

Each individual input argument _argi_ corresponds to one file, one segment corresponding to the argument _ARGI_.

Each combined output variable _OUTi_ is a collection of the corresponding individual output variables _outi_.

# Examples

## `aud.brightness`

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


function out = routine(d,f,f0)
    e = d.apply(@algo,{f,f0},{'element'},3);
    out = {e};
end
```
Cf. [`sig.data.apply`](https://github.com/olivierlar/miningsuite/wiki/sig.data#apply)

## `sig.rms`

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


function d = routine_norm(d,Ssize,dim)
    d = d.apply(@afternorm,{Ssize},{dim},Inf);
end
```
Cf. [`sig.data.apply`](https://github.com/olivierlar/miningsuite/wiki/sig.data#apply)