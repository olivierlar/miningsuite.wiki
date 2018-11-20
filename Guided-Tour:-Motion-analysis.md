This is a part of the [_MiningSuite_ Guided Tour](https://github.com/olivierlar/miningsuite/wiki/Guided-Tour).

This section gives a brief tour of features available in the _PatMinr_ package, with is mainly an integration of the [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox).

The list of commands is also available in the script `phy.mocap`.

# Reading, Editing, and Visualizing MoCap Data

Load a mocap file (from Qualisys) and visualise the movement (a person walking):
```
p = phy.point('walk.tsv')
```

You can turn off the display of the index numbers:
```
phy.pref('DisplayIndex',0)
p
```

By default, the motion visualisation is real-time. Frames of the video are dropped in order to ensure the real-time quality. You can toggle off the frame drop. Since all frames are displayed, the video is slower.
```
phy.pref('DropFrame',0)
p
```

To revert to default options:
```
phy.pref('Default')
```

Some markers positions were not properly recorded. The missing points can be reconstructed:
```
p = phy.point('walk.tsv','Fill')
```

The mocap data can be turned into a signal using [`sig.signal`](https://github.com/olivierlar/miningsuite/wiki/sig.signal). Let's select marker #3 and the third spatial dimension:
```
s = sig.signal(p,'Point',3,'Dim',3)
```

We can select a particular point of time (or temporal region):
```
p = phy.point('walk.tsv','Fill','Extract',160,160,'sp')
```

The points can be connected together to form a stick figure:
```
p = phy.point('walk.tsv','Fill','Connect',mapar)
```