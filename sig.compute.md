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