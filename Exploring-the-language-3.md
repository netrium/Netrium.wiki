# Making Decisions

Real world contracts include 4 main types of decision making:

1. Or - when the contract holder has to make one choice or another at an instant in time;
2. Anytime - when the contract holder can make once choice or another at any moment in time;
2. Until - when a contract is valid only until an observable external condition has been met;
3. Conditional - when a contract only becomes valid upon an observable condition becoming true.

## Introducing Optionality

The `or` keyword allows the contract to make a decision at a precise moment in time (for example, with a European option). Decisions must always be supplied - with a timestamp that they were made at - in the [Observable database](https://github.com/netrium/Netrium/wiki/Observing-External-Data). This can be used to support options and other path dependent contracts. `or` is always accompanied by a label, which allows the decision to be addressed at runtime.

```haskell
contract =  or "foo" (one (Financial gbp cash Nothing)) Zero
```

In the above example, the decision named 'foo' must be supplied by the contract acquirer. If they select to take the option 'foo', they will receive one GBP, otherwise Zero.

The Syntax Tree:

![Syntax Tree](http://netrium.org/files/orFoo1.contract.st.svg)

The Decision Tree:

![Decision Tree](http://netrium.org/files/orFoo.contract.dt.svg)

## Contract Termination Upon Events

```haskell
contract =  until cparbFoo (one (Financial gbp cash Nothing)) 
```

In the above contract (which is rather abnormal!), the contract acquirer will receive one GBP unless at the moment of acquisition, the [external observable](https://github.com/netrium/Netrium/wiki/Observing-External-Data) `cparbFoo` has the value `True`. This is normally used for certain families of options.

The Syntax Tree:

![Syntax Tree](http://netrium.org/files/UntilFoo.contract.st.svg)

The Decision Tree:

![Decision Tree](http://netrium.org/files/UntilFoo.contract.dt.svg)


## Contract Enablement Upon Events

```haskell
contract =  anytime "foo" cparbFoo (one (Financial gbp cash Nothing)) 
```

In the above contract (which is also rather abnormal!), the contract acquirer will receive one GBP only once the [external observable](https://github.com/netrium/Netrium/wiki/Observing-External-Data) `cparbFoo` has the value `True`. This is normally used for certain families of options (such as American or Bermudan exercise options).

The Syntax Tree:

![Syntax Tree](http://netrium.org/files/AnytimeFoo.contract.st.svg)

The Decision Tree (note the increased complexity!):

![Decision Tree](http://netrium.org/files/AnytimeFoo.contract.dt.svg)

## Making Conditional Decisions

Sometimes, contracts need to do one thing or another, based not upon a contractual decision, but rather due to an [external observable](https://github.com/netrium/Netrium/wiki/Observing-External-Data) - for example, a Barrier Option.

```haskell
contract =  cond cparbFoo (one (Financial gbp cash Nothing)) (one (Financial eur cash Nothing)) 
```

The above contract works as follows: if, at the moment of acquisition, the external observable `cparbFoo` is True, the acquirer receives one GBP, otherwise one EUR.

The Syntax Tree:

![Syntax Tree](http://netrium.org/files/CondFoo.contract.st.svg)

The Decision Tree:

![Decision Tree](http://netrium.org/files/CondFoo.contract.dt.svg)


# Next

[The role of Time](https://github.com/netrium/Netrium/wiki/Exploring-The-Language-2)
