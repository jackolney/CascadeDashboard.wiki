_23/11/16_

---

### Updates

- [x] There exists an issue whereby if an initial value is missing in say 2010 for `PLHIV Diagnosed`, the model looks UP to `PLHIV` as the upper bound. However, if a value for `PLHIV Diagnosed` is supplied in 2011, we often find that values picked in 2010 are TOO HIGH to match those in 2011. [This is illustrated in the Nigeria example.](https://github.com/jackolney/WhoCascade/issues/14)
    - __This has now been fixed. When identifying initial values, for a specific indicator, the model looks temporally before vertically to identify an upper bound. Also the lower bound is set to zero, but this is then raised by the `FindSense()` that prevents non-sensical simulations being run.__
    - __Additionally, I have widened the upper and lower bounds around data to `±50%` from `±25%`__
    - Finally, there still exists an issue that _any_ value entered is looked at to assess initial values, even those that are likely wrong, so maybe we could introduce a weighting scheme here too?

- [x] Re: This [issue](https://github.com/jackolney/CascadeDashboard/issues/4) regarding the normalisation of data during calibration.
    - __This issue is now closed. I believe I have fixed the issue, it surrounded the normalisation of datasets__

- [x] Alternate optimisation strategies. e.g. focusing on diagnostic strategies. Slider for changing VS target (0.73)
    - __Follow [HERE](https://github.com/jackolney/CascadeDashboard/issues/5) for updates.__
    - __Done.__

- [x] Assumptions around adherence to treatment, leading to minor increases in new infections and AIDS deaths
    - __This has now been rectified. The method of calculating new infections and AIDS deaths has been updated__
    - __These however are still highly dependent upon adherence and ART dropout rates__
    - __A further attempted fix has been to reduce ART dropout from 0.05 as the max to 0.01__

- [x] Increasing cost of finding those last HIV-positive individuals. Can we neaten our strategy here?
    - __expanded the explanation on cost, in both app and report__

- [ ] Prevention strategy? Reducing incidence by `x` for `y`?
    - __`beta * w` where `w` is some prevention strategy??__
    - __An intervention that weights `beta` somehow could be included in the optimisation strategy and added to the expand.grid matrix in `GetParaMatrixRun()`__
    - How would this be costed though? Illustrate output as 'infections averted'. What about costs for providing PrEP to uninfected individuals? Cost that in a similar fashion to HIV-testing?
    - See [__HERE__](https://github.com/jackolney/CascadeDashboard/wiki/Longer-Term-Updates) for more details.

- [ ] `optim()` calibration method? Justified? Alternative is to __PIN__ specific values? (can we do this with JS?)
    - __Do we really know about values definitely though?__

---

### Updates following meeting with Jeff on 13/01/17

- [ ] Structural changes to calibration to look at fitting percentages
    - Calibrate to % diagnosed given by PHIA
    - Calibrate to percentage given by DHS too
    - _Conversely, are these values any more/less accurate than the numbers_
    - Regardless, we need a way of fitting to the PHIA data (numbers _or_ percentage)
    - And then figuring out how to weight the data accordingly

- [x] Compare model output to Spectrum estimates of PLHIV and look at how uncertainty intervals compare - [**HERE**](https://github.com/jackolney/CascadeDashboard/issues/6)

- [ ] Look at how lowering incidence impacts results
    - If we reduce `beta` by say 50% (like in the prevention branch), what happens to new infections? Are they still constant?
    - Look at `transmission rate = # new infections / total PLHIV`
    - Also, look at value of `beta`

- [ ] Work on draft presentation for CROI