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