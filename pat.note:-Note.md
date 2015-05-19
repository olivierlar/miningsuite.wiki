# General description

A note is defined in general as an elementary item, or symbol, found in the analysed document.

It is a subclass of `seq.note`.

# Properties

Besides the properties of the superclass `seq.note`:

- `occurrences`: the occurrences of patterns that terminate at that note. It is a cell array of objects of class [`pat.occurrence`](https://github.com/olivierlar/miningsuite/wiki/pat.occurrence:-Pattern-occurrence).