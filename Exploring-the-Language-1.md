# Increasing the Complexity

## Joining two contracts

The following sample contract extends the top contract by adding a payment (`give`) of one EUR to the existing receipt of one GBP at the time of acquisition.

```haskell
contract = one (Financial gbp cash Nothing) `and` give (one (Financial eur cash Nothing))
```

The Syntax Tree is now:

![Syntax Tree](http://netrium.org/files/receiveGBPandgiveEUR.contract.st.svg)

The Decision Tree now shows this as follows:

![Decision Tree](http://netrium.org/files/receiveGBPandgiveEUR.contract.dt.svg)

## Going beyond One

```haskell
contract = scale 1000 (one (Financial gbp cash Nothing))
```

The `scale` keyword acts as a multiplier. It is used to multiply the child contract by a factor. In the above example, the contract acquirer now receives 1,000 GBP at the moment of contract acquisition.

The Syntax Tree for this contract:

![Decision Tree](http://netrium.org/files/scale1000GBP.contract.st.svg)

The Decision Tree now shows:

![Decision Tree](http://netrium.org/files/scale1000GBP.contract.dt.svg)

`scale` can be added to a contract many times. There are times that this can be useful, especially when working with multiple independent external observables.

```haskell
contract = scale 2000 (scale 1000 (one (Financial gbp cash Nothing)))
```

This now shows as:

![Syntax Tree](http://netrium.org/files/scale2000then1000GBP.contract.st.svg)

The Decision Tree now shows:

![Decision Tree](http://netrium.org/files/scale2000then1000GBP.contract.dt.svg)

# Samples

A suite of samples is available [here](https://github.com/netrium/Netrium/wiki/Energy-Derivative-Samples).