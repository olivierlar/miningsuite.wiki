# Description

`sig.options` construct the _optionsChosen_ structure array containing the specific option choices, based on the _optionsAvailable_ structure array and on the arguments given when calling the operator

# _optionsAvailable_ structure array

The structure array is composed of a certain number of fields corresponding to different options.

Each field (i.e., each option) has a name, which will be used as keyword in the operator code, and a value, which is itself a structure array.

Each option structure array is composed of the following fields:
* a `key` field indicating the keyword(s) used to indicate this particular option when calling the operator. For instance, for a given operator `sig.operator`, `options.thresh.key = 'Threshold'` indicates that the `thresh` option is accessible through the operator syntax `sig.operator(..., 'Threshold',...)`. Instead of a single string, a cell array of strings can be used instead to indicate accepted variant for the keyword.
 