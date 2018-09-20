`sig.operate` performs the techniques underlying the _MiningSuite_, such as efficient memory management, in a transparent way. It is internally called by all operators available to users in _SigMinr_, _AudMinr_, _VocMinr_ and audio-based approaches in _MusMinr_.

Syntax: _out_ `= operate(`_pack_`,`_name_`,`_options_`,`_init_`,`_main_`,`_after_`,`_argin_`,`_combine_`,`_extensive_`)`, where:
* _pack_ is the package name (`'sig'` for _SigMinr_, etc.)
* _name_ is the operator name (`'signal'` for `sig.signal`)
* _init_ is the handle to the initialiser function (cf. below)
