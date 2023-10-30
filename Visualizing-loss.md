Can we visualize loss as "stress" being put on visible lines? This is hard because there's not a direct mapping from loss to lines or even really from parameters to loss.

Maybe something like this: imagine a line with length `L`. We have parameters `P` and a `loss` function.
Can we define a `tension` for `L` as:

`tension(L) = loss(P + dP/dL) - loss(P)`

And then we use color/stroke to visualize the sign and magnitude of `tension(L)`?