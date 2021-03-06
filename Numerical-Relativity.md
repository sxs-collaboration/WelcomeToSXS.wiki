Numerical relativity (NR) is the practice of solving the equations governing spacetime on the computer. In order to effectively use NR, it is useful to have background knowledge in general relativity (GR), resources for which you can find [here](General-Relativity).

### Getting started

One of the best texts to start off with is [Baumgarte and Shapiro (B+S)](https://books.google.com/books/about/Numerical_Relativity.html?id=dxU1OEinvRUC), Chapter 2. The reason B+S is so good is that it really tries to summarize and explain numerical relativity while having lots of examples from papers written by people in the field. Ask people at your institution for a copy if you cannot buy one (there's also a set of [notes](https://arxiv.org/abs/gr-qc/0211028) by the authors on arXiv, but these suffer from not having a lot of the very useful illustrations). If no one has a copy, let Masha know and she can send you a pdf. 

As you read, make sure you become familiar with the following concepts: _slicing_, _spatial metric_, _lapse_, _shift_, _extrinsic curvature_, _timelike unit normal_, _3+1 ADM equations_, _Hamiltonian constraint_, _momentum constraint_. 

### Evolution equations

While you may now be familiar with the 3+1 ADM equations, simulations in SpEC and SpECTRE are actually performed using the generalized harmonic formulation of GR. [This paper](https://arxiv.org/abs/gr-qc/0512093) by Lindblom et al. is a great resource, and includes precisely the evolution equations that are used in SpEC / SpECTRE. 

As you read, make sure you become familiar with the following concepts: _constraints_, _constraint damping_, _well-posedness_, _strong-hyperbolicity_. 

### Initial data

Now let's say you want to construct some (binary) black hole initial data. **Chapters 3 and 12 of B+S are extremely useful for this**. Focus on the Extended Conformal Thin Sandwich formalism

For more technical SpEC-specific initial data techniques, you can see

1. [Excision boundary conditions for black hole initial data](https://arxiv.org/abs/gr-qc/0407078)
2. [Binary-black-hole initial data with nearly-extremal spins](https://arxiv.org/abs/0805.4192)
3. [Improvements to the construction of binary black hole initial data](https://arxiv.org/abs/1506.01689)
4. [Constructing a boosted, spinning black hole in the damped harmonic gauge](https://arxiv.org/abs/1808.07490)
5. [Initial data for black hole-neutron star binaries](https://arxiv.org/abs/0804.3787)
6. [Initial data for binary neutron star systems with spinning NSs](https://arxiv.org/abs/1508.06986)
7. [Initial data for black hole-neutron star with spinning NSs](https://arxiv.org/abs/1607.07962)

### Horizons

Now let's say you want to look at apparent or event horizons. **Chapter 7 of B+S is a great introduction**, and includes a lot of additional references. 

For specific details (including implementations used in SpEC), you can see

1. [Revisiting Event Horizon Finders](https://arxiv.org/abs/0809.2628)
2. [A Parallel Adaptive Event Horizon Finder for Numerical Relativity](https://arxiv.org/abs/1606.00437)
2. [Event and Apparent Horizon Finders for 3+1 Numerical Relativity](https://arxiv.org/abs/gr-qc/0512169)

### Details of binary black hole simulations

SpEC and SpECTRE use a lot of tools to merge binary black holes, including excision, and clever choices of coordinates and maps. As an introduction to excision, **see B+S Chapter 13**.

For SpEC specific details, see

1. [Solving Einstein's Equations With Dual Coordinate Frames](https://arxiv.org/abs/gr-qc/0607056)
2. [Dynamical Excision Boundaries in Spectral Evolutions of Binary Black Hole Spacetimes](https://arxiv.org/abs/1211.6079)

As you read, make sure you become familiar with the following terms: _excision_, _dual frames_, _inertial frame_, _control systems_

### Details of fluid simulations

The standard SpEC algorithm for general relativistic hydrodynamics is described in :
1. [Original paper on hydrodynamics methods in SpEC](https://arxiv.org/abs/0809.0002)
2. [More modern methods for fluid evolutions in SpEC (in Appendix)](https://arxiv.org/abs/1212.4810)

Additionally, a number of physics modules have been added to SpEC over the year:
1. [Neutrino cooling / leakage](https://arxiv.org/abs/1304.3384)
2. [Approximate neutrino transport](https://arxiv.org/abs/1502.04146)
3. [Magnetic fields](https://arxiv.org/abs/1405.2144)

### Gravitational wave extraction

For a brief overview of what we specifically do for waveforms in our catalog, see sections 2.3 and 2.4 of [The SXS Collaboration catalog of binary black hole simulations](https://arxiv.org/abs/1904.04831).

More details about the extrapolation procedure in particular can be found in [Extending Gravitational Wave Extraction Using Weyl Characteristic Fields](https://arxiv.org/abs/2010.15200).

For a thorough review of wave extraction in general there is a fantastic review paper, [Extraction of gravitational waves in numerical relativity](https://arxiv.org/abs/1606.02532). Sections 3.3 and 4 are of particular relevance for how our extraction-extrapolation procedure works.

### Cauchy Characteristic Extraction (CCE)

SpEC and SpECTRE both now have (early) working versions of a more robust extraction method known as CCE. CCE performs a secondary nonlinear field simulation in the space between the wave extraction surface and asymptotic null infinity. For a tutorial on how to use SpECTRE CCE (this is the recommended route, as it is faster and provides more output quantities) and reading material for details, see the page [CCE tutorial](CCETutorial).

### Numerical methods

For an introduction to numerical methods in general, your best bet is of course [Numerical Recipes](https://www.amazon.com/Numerical-Recipes-3rd-Scientific-Computing/dp/0521880688/ref=sr_1_1?dchild=1&keywords=numerical+recipes&qid=1596575828&sr=8-1). Everything from doing an integral numerically to an introduction to spectral methods is described there. But you'll need something else when you get to pde's.

Books specifically geared toward the methods we use in SpEC or SpECTRE include the following:
1) Rezzolla and Zanotti, Relatvistic Hydodynamics, which has a thorough discussion of virtually everything. Many libraries have the ebook version.
2) Hesthaven, Gottlieb and Gottlieb, Spectral Methods for Time-Dependent Problems. A basic introduction with some mathematical background.
3) Hesthaven, Numerical Methods for Conservation Laws. A pretty thorough survey of all the current finite-difference, DG, and spectral methods currently in use.

