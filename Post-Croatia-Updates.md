_23/11/16_

---

### Updates

- [x] There exists an issue whereby if an initial value is missing in say 2010 for `PLHIV Diagnosed`, the model looks UP to `PLHIV` as the upper bound. However, if a value for `PLHIV Diagnosed` is supplied in 2011, we often find that values picked in 2010 are TOO HIGH to match those in 2011. [This is illustrated in the Nigeria example.](https://github.com/jackolney/WhoCascade/issues/14)
    - __This has now been fixed. When identifying initial values, for a specific indicator, the model looks temporally before vertically to identify an upper bound. Also the lower bound is set to zero, but this is then raised by the `FindSense()` that prevents non-sensical simulations being run.__