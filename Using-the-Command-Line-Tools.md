The following works through using the Netrium command line tools on Windows:

Assumptions:

* You've created a folder where all files will be saved;
* You've got Netrium running and in a command line window, it will execute if you enter the command ```normalise --version```

# Step 1: Author the Sample Contract

The sample contract we are using to show how the tools works is very simple - it delivers a GBP amount defined by 'cpardAmount' on two dates.

```haskell
contract = when (at (date 2011 07 20)) (scale cpardAmount (one (Financial gbp cash Nothing))) `and` when (at (date 2011 07 21)) (scale cpardAmount (one (Financial gbp cash Nothing)))
```

Copy this text, and save it to a file named ```demo.contact```

## Step 2: Author the Contract Observables file

To successfully compile the contract, we have to let Netrium know what the type of 'cpardAmount' is. To do this, we will need to author a contract specific Observables file to define the types of variables declared in the contract. Create a file named ```demo.obsdb.xml```, add the below text, and save it.

```xml
<?xml version='1.0' ?>
<ObservableDB>
  <ObservableDecl name="cpardAmount"><Double/></ObservableDecl>
</ObservableDB>
```

Note that there is an Observable Declaration for ```cpardAmount```, and it has a type of Double. Netrium only supports Boolean and Double types.

## Step 3: Author or reuse a UnitsDB

[UnitsDB files](https://github.com/netrium/Netrium/wiki/Static-Data) are used to introduce new language elements into Netrium to add various static data elements, such as currencies, cash flow types etc.

For this sample, copy the ```Units.DB.xml``` file from the [examples folder](https://github.com/netrium/Netrium/tree/master/examples) into your working folder. 

## Step 3: Compile the contract

In a command line window, we will need to now issue the command:

```
normalise --obs-db=demo.obsdb.xml --units-db=units.db.xml demo.contract
```

This will now compile the contract, and produce an output ```demo.contract.xml``` file which we can use further. For information, the contract now looks (note the relatively non-standard HaXml formatting; this can be turned off by using the ```--fast``` flag) as follows:

```xml
<?xml version='1.0' ?>
<And
  ><When
    ><At
    >2011-07-20 00:00:00 UTC</At
    ><Scale
      ><NamedVal
      >cpardAmount</NamedVal
      ><One
        ><Financial
          ><Currency
          >gbp</Currency
          ><CashFlowType
          >cash</CashFlowType></Financial></One></Scale></When
  ><When
    ><At
    >2011-07-21 00:00:00 UTC</At
    ><Scale
      ><NamedVal
      >cpardAmount</NamedVal
      ><One
        ><Financial
          ><Currency
          >gbp</Currency
          ><CashFlowType
          >cash</CashFlowType></Financial></One></Scale></When></And>
```

## Visualise the Contract

Now that we have a contract that has been compiled, we can visualise it to see what it looks like in a tree form. To do this, we use the visualise command line tool:

```visualise demo.contract.xml --png```

This command creates a PNG file named ```demo.contract.png``` representing the contract. Note that GraphViz is used internally, and it has limits to the size of PNG file that it can author. It is recommended for larger contracts that SVG files are used.