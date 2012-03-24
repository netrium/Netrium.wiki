# About the Language

Netrium is a Haskell based Domain Specific Language. 

# Language Core Con­cepts

_Note: Images on this page are in the Scalable Vector Graphic format._

The simplest way to under­stand the lan­guage is to look at a the most basic of contracts - the receipt of 1 GBP at the moment of contract acquisition:

```haskell
  contract = One (Financial gbp cash Nothing)
```

This example is broken down into the fol­low­ing elements:

<table>
  <tr>
    <th>Item</th><th>Meaning</th>
  </tr>
  <tr>
    <td>contract</td><td>this iden­ti­fies this block of code as the contract.</td>
  </tr>
  <tr>
    <td>One</td><td>this means that at the time of acquis­i­tion of the con­tract, the acquirer receives One of some­thing. One is part of the core com­bin­ator lib­rary built into Netrium.</td>
  </tr>
  <tr>
    <td>Financial</td><td>this means that the some­thing is Financial (as opposed to Physical)</td>
  </tr>
<tr>
    <td>gbp</td><td>this fur­ther defines the Fin­an­cial as being held in the cur­rency of GBP (see <a href="https://github.com/netrium/Netrium/wiki/Static-Data">Static Data</a> for more information on this).</td>
  </tr>
<tr>
    <td>cash</td><td>this fur­ther defines the Fin­an­cial as rep­res­ent­ing a cash­flow type of ‘cash’ (see <a href="https://github.com/netrium/Netrium/wiki/Static-Data">Static Data</a> for more information on this).</td>
  </tr>
<tr>
    <td>Nothing</td><td>this sets the Portfolio to nothing (Nothing as defined in Haskell's <a href="http://www.haskell.org/ghc/docs/6.10.2/html/libraries/base/Data-Maybe.html">Maybe datatype</a>) as for this sample, it is not relevant. If you're curious, Portfolio is defined as 
```haskell
Maybe Portfolio
```
 meaning that if you'd like to supply a value you would need to apply Just, as in: 
```haskell
contract = One (Financial gbp cash (Just (Portfolio "cash")))
```
 </td>
  </tr>
</table>

## Compiled Source

Once run through the [Netrium compiler](https://github.com/netrium/Netrium/wiki/Command-Line-Tools), the system outputs an executable XML representation of the contract. This executable representation can then be run through the [visualisation process](https://github.com/netrium/Netrium/wiki/Command-Line-Tools), which provide two important views on the contract:

### Syntax Tree

The Syntax Tree shows the structure of the contract, and can be invaluable in understanding path-dependant contracts. For the above simple example, the tree is:
![Syntax Tree](http://netrium.org/files/Contract-Tree.png)

### Decision Tree

The Decision Tree shows the operational semantics of the contract. For the above sample, when setting acquisition time to 00:00:00 on 1/1/2011 is:
![Decision Tree](http://netrium.org/files/Execution-Tree.png)



# Language Elements

Before tak­ing you through some more examples of how con­tracts are con­struc­ted in Net­rium, it is use­ful to under­stand the core lan­guage com­bin­at­ors avail­able for use to the structurer:

<table>
  <tr>
    <th>Ele­ment</th><th>Usage</th>
  </tr>
<tr><td>Zero</td><td>Rep­res­ents a ‘zero’ con­tract — it holds no value.</td></tr>
<tr><td>One</td><td>Rep­res­ents a single ‘some­thing’ — where some­thing is either Fin­an­cial or Physical.</td></tr>
<tr><td>And</td><td>Com­bines two con­tracts into a new con­tract. Both chil­dren are acquired simultaneously.</td></tr>
<tr><td>Give</td><td>Inverts the dir­ec­tion of flow from Receive to Give.</td></tr>
<tr><td>Or</td><td>Allows a user to make a named decision; used mostly around options.</td></tr>
<tr><td>Cond</td><td>Allows the con­tract to make a decision based on an external observ­able.</td></tr>
<tr><td>Scale</td><td>Mul­ti­plies the child con­tract (nor­mally a ‘One’, but can be a set of nes­ted of ‘Scales’). .</td></tr>
<tr><td>Read</td><td>Accesses named vari­ables. Vari­ables can undergo con­trolled determ­in­istic muta­tion through the math­em­at­ical lan­guage avail­able to Net­rium developers.</td></tr>
<tr><td>When</td><td>All ele­ments beneath a when will ‘wait’ until the asso­ci­ated time.</td></tr>
<tr><td>Anytime</td><td>The chil­dren are instantly activ­ated the moment the con­di­tion in the Any­time becomes true.</td></tr>
<tr><td>Until</td><td>The chil­dren are instantly des­troyed the moment the con­di­tion in the Until becomes true.</td></tr>
<tr><td>AllOf</td><td>This com­bines a list of con­tracts into an And tree.</td></tr>
<tr><td>Financial</td><td>This allows us to model a Fin­an­cial contract.</td></tr>
<tr><td>Physical</td><td>This allows us to model a Phys­ical contract.</td></tr>
</table>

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