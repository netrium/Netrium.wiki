One key feature of the Netrium Language is the ability to incorporate financial market elements directly into the language. The following elements are directly configurable via editing the Units.db.xml (an example file is found in the source code under the `examples` folder).

These elements are:

## Cash Flow Types

for example: cash, premiums, interest payments, initial margins etc.

```xml
    <CashFlowTypeDecl name="cash"/>
```

## Commodities 

```xml
  <CommodityDecl name="gas"/>
```

Commodities, for example: gas, electricity, carbon, brentoil etc.

## Units of Measure

```xml
   <UnitDecl name="mwh"/>
```

Units of Measure, for example: mwh, bbl, tons, thm, aau etc.

## Locations

```xml
  <LocationDecl name="nbp"/>
```

Locations, for example: nbp, uk, eu, ara, amprionHVG etc.

## Currencies

```xml
  <CurrencyDecl name="gbp"/>
```

Currencies, for example: gbp, eur, usd, yen etc.

Once declared in the Units.db.xml file, they can be used as if they were a part of the language. Note that this means that the declared items must comply with Haskell naming conventions - i.e. they must be a single word, and start with a lowercase letter.

# Next

A suite of samples is available [here](https://github.com/netrium/Netrium/wiki/Energy-Derivative-Samples).