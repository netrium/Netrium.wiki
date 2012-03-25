# Making Decisions

Return to [Increasing the Complexity](https://github.com/netrium/Netrium/wiki/Exploring-the-Language-1)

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

In the above contract (which is rather abnormal!), the contract acquirer will receive one GBP unless at the moment of acquisition, the [external observable](https://github.com/netrium/Netrium/wiki/Observing-External-Data) `cparbFoo` has the value `True`. This is normally used for certain families of options and limit contracts.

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

## Making Complex Decisions

Sometimes the decisions to be made are not simply Yes/No, but rather a complex chain of decisions, such as is found in a Gas Swing contract. A Gas Swing Contract allows the contract holder to make 3 decisions on regular schedule - to select a low, a normal or a high level of gas delivery. A snippet from the Decision Tree for a Gas Swing:

![Choices](http://netrium.org/files/dectreechoice.png)

The above diagram shows the two tiers of decisions required to make 3 possible selections. For example:

* To select Normal delivery level, the contract execution process sets the choice "selection[normal]" to true;
* To select High delivery level, the contract execution process has to perform the following selections: "selection[normal]" and "selection[low-high]" must be both false;
* To select Low delivery level, the contract execution process has to perform the following selections: "selection[normal]" must be false and "selection[low-high]" must be true;

Since these contracts are normally highly customised, it is normal for a custom user interface to be built to execute and manage them. In these cases, the user interface can easily be authored to hide this complexity.

# Next

[Stateful Contracts](https://github.com/netrium/Netrium/wiki/Stateful-Contracts)
