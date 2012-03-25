# Stateful contracts

Return to [Making Decisions](https://github.com/netrium/Netrium/wiki/Exploring-the-language-3)

Some contracts require the need to maintain some form of internal state, either for constraining decisions (for example, with a Virtual Power Plant or [Gas Swing](https://github.com/netrium/Netrium/blob/master/examples/GasSwing.contract)) or for performing stageful computations (for example, with a [Weather Derivative](https://github.com/netrium/Netrium/blob/master/examples/WeatherContingent.contract)).

Netrium uses the Read/`LetIn` keyword to allow state to be maintained inside the contract. Note that since Haskell variables are immutable, each instance of the keyword is actually working on an independent variable. It can be made to appear as if it is working on the same variable through variable name sharing.

For the Gas Swing Contract, where the read/`LetIn` process is used to constrain the number of variations from the Normal delivery level allowed over the lifetime of the contract, the process is as follows:

First, the contract sets the constraint:

![Set Variable](http://netrium.org/files/SetVariable.png)

Next, the contract checks the state of the constraint:

![Check Variable](http://netrium.org/files/CheckVariable.png)

Finally, the contract alters the value in the constraint:

![Mutate Variable](http://netrium.org/files/MutateVariable.png)
# Next

[The role of Time](https://github.com/netrium/Netrium/wiki/Exploring-The-Language-2)
