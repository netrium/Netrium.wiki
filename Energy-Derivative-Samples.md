# Energy Derivative Samples

The following worked through samples show how to build typical Energy Derivatives.

## Simple UK Gas Forward

The following sample captures the physical and cash flows found in a simple monthly UK Gas Forward delivering 100 Therms per day for each day in April 2012.

```haskell
import Common

contract =
   forward
       (fixedFee generalFee 100)
       (Market gas thm nbp)
       1000
       0.67 gbp cash
       [ date 2012 4 d | d <- [1..30] ]
       [ date 2012 4 d | d <- [1..30] ]
```