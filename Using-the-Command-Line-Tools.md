The following works through using the Netrium command line tools on Windows:

# The Contract

```haskell
contract = when (at (date 2011 07 20)) (scale cpardAmount (one (Financial gbp cash Nothing))) `and` when (at (date 2011 07 21)) (scale cpardAmount (one (Financial gbp cash Nothing)))
```