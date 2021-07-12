I didn't know where we should put discussions like this, so I put it in the wiki for now.
Let me *(Tasqu)* know if you think we should relocate my rant 😄 

# The problem:

At the moment, `SpineInterface.jl` supports two different types of time-dependent data:

1. `TimeSeries`, which are essentially exactly what one would expect: an array of `DateTime`s and an array of the corresponding values.

2. `TimePattern`, which is essentially a `Dict` mapping certain time periods *(`PeriodCollection`)* to the desired values.

`SpineInterface.jl` currently lacks any arithmetic to deal with `TimeSeries` and `TimePattern` types, so e.g. summing together two `TimeSeries` isn't supported.
Funnily enough, we've never had to do stuff like this in `SpineOpt.jl`, as we're always only operating with values inside the `TimeSeries` and `TimePattern` types, but never with them directly.
However, when doing any sort of data processing using `SpineInterface.jl`, this lack of arithmetic is something one runs into immediately when dealing with potentially time-dependent data.
I spent a little too much time thinking about this last week, so I thought I'd share my thoughts.


# The immediate fix to the situation:
## `TimeSeries-TimeSeries` arithmetic

Implementing rudimentary arithmetic for `TimeSeries` should be pretty straightforward, except we'll currently have to make some assumptions to cover some special cases.
In general, performing any simple arithmetic *(+, -, \*, /)* with two `TimeSeries` simply comes down to the following:

1. Merge and sort the timestamps from both `TimeSeries` to form the new index set.

2. Sample both `TimeSeries` with each timestamp on the merged index set, perform the desired arithmetic operation, and save the resulting value for the corresponding timestamp.

Which is all nice and clear, **as long as the two `TimeSeries` have the exact same set of timestamps.**
Otherwise, we start to run into issues regarding how to interpolate and extrapolate `TimeSeries`:

- Currently, `SpineInterface.jl` has a built-in assumption about how to interpolate `TimeSeries`: simply use the latest value.

- For the immediate fix, we could implement something similarly simplistic for the extrapolation: e.g. simply use a zero.

However, I feel like these aren't really ideal to have as assumptions, and should be up to the user to decide.
See the *Re-imagining time-dependent data* section later for a proposal how interpolation and extrapolation of time-dependent data should be handled, in my opinion.


## `TimeSeries-TimePattern` arithmetic

In principle, the basic idea behind the arithmetic stays the same: sample both types to construct the combined product.
However, `TimePatterns` are much more vague with their timestamps than `TimeSeries`, and combining the timestamps is out of the question.
Still, we can at least do the following:

1. Use the timestamps from the `TimeSeries` to sample both the `TimeSeries` and the `TimePattern`.

2. Perform the desired operation for the obtained values, and save the result in a new `TimeSeries`.

Thus, any arithmetic between a `TimeSeries` and a `TimePattern` would yield a `TimeSeries` as a result.
I don't know if there would be any sense in forcing the opposite, where the `TimeSeries` is sampled with the `TimePattern` keys to form a new `TimePattern`, as we have no guarantee that the `TimeSeries` would repeat in sync with the `TimePattern`.

Similar to the `TimeSeries-TimeSeries` arithmetic, we might have to make assumptions about interpolating/extrapolating the `TimePattern`:

- In the case of the `TimePattern`, though, it might make more sense to simply assume missing values as zeroes than use the latest valid value.

- What does "extrapolation" really even mean for repeating `TimePattern`s? 

## `TimePattern-TimePattern` arithmetic?

This one is a bit of a beast.
The same basic principle of sampling both `TimePatterns` with a set of keys to perform the desired operation still stands, but obtaining the required set of keys can be really challenging *(or at least confusing)*.
I believe that the following **might** work for `TimePattern-TimePattern` arithmetic:

1. Take every unique combination of keys from both `TimePattern`s to form the keys for the combined `TimePattern`.

2. Sample values from both `TimePatterns` with the new keys to perform the desired operation.

However, I have no idea if step 1 is even possible with arbitrary `TimePattern`s.
Regardless, the question of interpolation/extrapolation still stands from the previous sections.

`TimePattern-TimePattern` arithmetic is probably not on top of our priority list, but I included it here for completeness' sake.


# Re-imagining time-dependent data:

TODO