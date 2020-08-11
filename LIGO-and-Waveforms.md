The detection and analysis of gravitational waves hinges on accurate models for the expected signal. Numerical relativity provides the only way to compute full waveforms for merging compact objects. Numerical waveforms have been heavily used to tune analytical models, explore the phenomenology of merging binaries, and even compared to the data directly.

## Waveforms



## Data analysis

1. The [first detection](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.116.061102) paper is a classic, but the parameter estimation [companion paper](https://arxiv.org/abs/1602.03840v2) includes a comprehensive description of parameter estimation. 
2. The second half of Maggiore's book introduces signal processing. 
3. The LVC [guide to data analysis](https://arxiv.org/abs/1908.11170) describes all aspects of the analysis of a transient signal, from detection to parameter estimation.

## Waveform models

GW data-analysis is built on waveform models, i.e. functions that can be called with concrete values of parameters for the compact object binaries (masses, spins, possibly others), and that returns a waveform within a fraction of a second.  For GW data-analysis, both the speed (fraction of a second), and the ability to pick any parameters is important.  There are three major families of waveform models, and here is one reference each for the state of the art as of August, 2020:
1. BBH-EOB models [SEOBNRv4PHM](https://arxiv.org/abs/2004.09442)
2. BBH-Phenomenological models [PhenomXPHM](https://arxiv.org/abs/2004.06503)
3. BBH-Surrogate models [NRsurr7dq4](https://arxiv.org/abs/1905.09300)

In addition, there are matter corrections, 

4. BNS-Tidal corrections to waveform models, [TidalV2](https://arxiv.org/abs/1905.06011)

And eccentric BBH waveform models are begin to appear,

5. toward eccentric waveform models, [Buades+](https://arxiv.org/abs/1909.11011)





## Testing GR

1. Presently, LIGO performs some tests of GR with gravitational wave observations. The [GW150914 testing GR paper](https://arxiv.org/abs/1602.03841) and [GWTC-1 paper](https://arxiv.org/abs/1903.04467) are good references for these tests. 
2. There is ongoing effort within SXS to generate NR merger waveforms in theories of gravity beyond general relativity, in order to perform model-dependent tests with LIGO observations. For more information on this, see [Okounkova et al](https://arxiv.org/abs/1911.02588), [Okounkova](https://arxiv.org/abs/2001.03571) and the references therein. 