Syncs different signals together.

# Syntax

`sig.sync(`_s1_`,`_t1_`,`_s2_`,`_t2_`,`...`)` where 
* each _si_ is either the name of an audio file, or a signal (i.e., a `sig.Signal` object);
* each _ti_ is the temporal position of the start of the signal _si_. If _ti_ is not indicated, _ti_ is set to 0 s. 
