# Observing External Data

In Netrium, almost all numbers that are exposed through the language can be accessed as Observables. Observables are time-dependent observations of either numeric or boolean data types.

```haskell
contract = scale cpardFoo (one (Financial eur cash Nothing)) 
```

In the above example, `cpardFoo` is registered in the Observable database as a double. When simulating the contract, a value will need to be supplied - along with a validity date - so that the contract can be successfully executed.


# Next

A suite of samples is available [here](https://github.com/netrium/Netrium/wiki/Energy-Derivative-Samples).