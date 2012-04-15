The following works through using the Netrium command line tools on Windows:

# The Contract

The contract is very simple - it delivers a GBP amount defined by 'cpardAmount' on two dates.

```haskell
contract = when (at (date 2011 07 20)) (scale cpardAmount (one (Financial gbp cash Nothing))) `and` when (at (date 2011 07 21)) (scale cpardAmount (one (Financial gbp cash Nothing)))
```

Take this text, and save it to a file named ```demo.contact```

## The Contract Observables file

To successfully compile the contract, we have to let Netrium know two key things: what 'gbp' and 'cash' mean, and what the type of 'cpardAmount' is.

First, we will define 'gbp' and 'cash' by referencing the sample UnitsDb.xml file. Next, we will need to author a contract specific Observables file to define the types of variables declared in the contract. Create a file named 

```demo.obsdb.xml``` and add the following text:
<?xml version='1.0' ?>
<ObservableDB>
  <ObservableDecl name="cpardAmount"><Double/></ObservableDecl>
</ObservableDB>
```xml


```