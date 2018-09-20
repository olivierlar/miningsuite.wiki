# Description

The `sig.data` class adds a syntactic layer on top of Matlab that makes operators' code simpler.
It it internally called by all operators available to users in _SigMinr_, _AudMinr_ and audio-based approaches in _MusMinr_, as well as by `sig.read`.

# Properties

A `sig.data` object contains the following properties:
* `content`: the actual data as a numeric array or cell array.
* `dims`: a description of the dimensions of the array represented in `content`.
* `layers`
* `multioutput`

# Syntax

`sig.data(`_content_`,`_dims`)`

# Methods

## `apply`

`sig.data.apply` applies a routine to a data, reformatting it if necessary so that its dimensions correspond to the given dimensions specification.

### Syntax

_d_`.apply(`_routine_`,`_args_`,`_dimfunc_`,`_maxdimfunc_`,`_type_`)`
where
* _d_ is the `sig.data` object to which the routine will be applied
* _routine_ is the function handler to the routine
* _args_ is a cell array of secondary arguments also sent to the routine
* _dimfunc_ is a cell array of dimension names, corresponding to the required format of the data, as considered in the _routine_. Dimension names are indicated in the dimension order commonly used in Matlab (raw, column, etc.)
* _maxdimfunc_ is the maximal number of dimensions accepted for the data as considered in the _routine_. If _d_ has a higher number of dimensions, _d_ is decomposed into a series of subarrays of dimension _maxdimfunc_.
* _type_ indicates whether the data content is an array (_type_ `== '()'`) or a cell array (_type_ `== '{}'`)

If _args_ is of the form `{`_arg1_`,`_arg2_`,`etc.`}`, _routine_ should be of the form:

`function `_out_` = `_routine_`(`_d_`,`_arg1_`,`_arg2_`,`etc.`)`

### Examples

#### `aud.brightness`

```
function out = routine(d,f,f0)
    e = d.apply(@algo,{f,f0},{'element'},3);
    out = {e};
end


function y = algo(m,f,f0)
    y = sum(m(f > f0,:,:)) ./ sum(m);
end
```
In the`algo` routine, the `m` matrix is of maximal dimension 3, and the first dimension correspond to `'element'`.

#### `sig.rms`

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


function d = afternorm(d,l)
    d = sqrt(d/l);
end
```
In the`afternorm ` routine, the `d` matrix can be of any dimension, and the first dimension correspond to `'element'` if this dimension exists in `x`, or `'sample'` in the other case.