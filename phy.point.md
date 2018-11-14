This operator represents, processes and displays point trajectories, corresponding for instance to motions.

# Accepted input formats

* file name:
Make sure that you include the file extension when specifying the file name. Currently accepted file formats: .tsv (as exported from Qualisys QTM).

* `phy.Point` object: for further transformations

# Transformation

* `phy.point(..., 'Fill')` fills gaps in motion capture data. Based on mcfillgaps from [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox)

* `phy.point(..., 'Connect',`_m_`)` connects points together, based on the matrix _m_. It is either a 2-row matrix where each column indicates a connection between two points, or a connection matrix following the [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox) convention (cf. `mapar` in [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox) Manual 1.5, pp. 28-29).

* `phy.point(..., 'Reduce',`_p_`)` converts markers into joints, based on the parameters stored in the structure _p_, following the [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox) convention (cf. `m2jpar` in [MoCap Toolbox](https://www.jyu.fi/hytk/fi/laitokset/mutku/en/research/materials/mocaptoolbox) Manual 1.5, pp. 46).

# Extraction

* `phy.point(…,‘Extract’,t1,t2,u)` extracts the trajectory between the dates `t1` and `t2`, expressed in the unit `u`. Possible units `u` = `‘s’` (seconds, by default) or `u` = `‘sp’` (sample index, starting from 1).

Alternative keyword: `‘Excerpt’`.