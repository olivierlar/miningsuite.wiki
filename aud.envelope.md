This operations is a specialisation of the general signal processing operator [sig.envelope](https://github.com/olivierlar/miningsuite/wiki/sig.envelope) focused on auditory models. 

# Flowchart Interconnections

Same as in [sig.envelope](https://github.com/olivierlar/miningsuite/wiki/sig.envelope).

# Post-processing options

* `aud.envelope(…,'Mu',`_mu_`)` computes the logarithm of the envelope, before the eventual differentiation, using a mu-law compression.. Default value for _mu_ when `'Mu'` is called: 100

* `aud.envelope(…,'Lambda',`_l_`)` sums the half-wave rectified envelope with the non-differentiated envelope, using the respective weight 0<l<1 and (1-l). Default value for _lambda_: .8

# Preselected model

* `aud.envelope(…,'Klapuri06') extracts the envelope following a modelling of human perception suggested in (Klapuri et al., 2006). This corresponds to
```
e = aud.envelope(…,'Spectro','UpSample','Mu','HalfwaveDiff','Lambda',.8);
sug.sum(e,'Adjacent',10)
```

# Accessible Output

Same as in [sig.envelope](https://github.com/olivierlar/miningsuite/wiki/sig.envelope).