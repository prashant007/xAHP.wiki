Imagine you want to buy a new car and are trying to decide between, say, a Honda CRV and a BMW X1. If the comparison is based on only one attribute, such as price or fuel economy, the decision is easy, at least if the attribute is measured with values from a type with a total order. More realistically, however, the decision must take into account several different attributes that cannot be directly compared with one another. 

For our example let's assume that we want to base our decision on price, fuel economy, and safety rating, which are all measured in different units (money, miles-per-gallon, and a number between 1 and 10, respectively). An AHP model of our example is shown below. 

<img src="https://i.ibb.co/zR4vZwf/AHP.png" alt="AHP" height="300" width="400">

## Language Imports
We begin by doing enabling the language pragma `DeriveAnyClass`and performing appropriate imports as shown below. The `Map.Strict` and `Tuple` are standard haskell libraries used in the code. `Record`, `Info` and `Valuation` are xAHP modules used for encoding the AHP. 

```haskell
{-# LANGUAGE DeriveAnyClass #-}

import qualified Data.Map.Strict as M
import Data.Tuple.OneTuple (OneTuple(..))

import Encoding.Record
import Encoding.Info
import Encoding.Valuation

import Explanation.MDS
import Explanation.Factor
```

## Building Mappings

To this end, we define data types for the different features on which to collect information and the cars that we plan to evaluate. `Opinion` data type is used to capture different opinions about what weighting scheme to use.
```haskell
data Car     = Honda | BMW | Toyota deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Feature = Price | MPG | Safety deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Opinion = Personal | Expert deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Weight  = Weighted deriving (Eq,Ord,Show,Enum,Bounded,Set)
```
Records are represented as mappings from features to their values (type `Rec Feature`), and the information about cars is stored in another mapping (of type `Info Car Feature`) whose co-domain is the type of feature records. Using a smart constructor `info` we construct a mapping of cars to feature records (the arrow `-->` is simply syntactic sugar for building pairs).

```haskell
carFeatures :: Info Car Feature
carFeatures = info [
  Honda --> [Price --> 34000, MPG --> 30, Safety --> 9.8],
  BMW   --> [Price --> 36000, MPG --> 32, Safety --> 9.1]]
```
We can add an extra car at a later point for compairson as shown below. 

```haskell
threeCars :: Info Car Feature
threeCars = carFeatures `union` info [
  Toyota --> [Price --> 27000, MPG --> 30, Safety --> 9.4]]
```
We can record the different preferences about how to weight attributes in the same way as the data about car features as shown below. 

```haskell
featureOpinions :: Info Feature Opinion
featureOpinions = info [Price  --> [Personal --> 5, Expert --> 3],
                        MPG    --> [Personal --> 3, Expert --> 5],
                        Safety --> [Personal --> 2, Expert --> 2]]
```
We also assign weights to the personal and the expert opinions as shown below: 

```haskell
weight :: a -> [(Weight,a)]
weight x = [Weighted --> x]

weights :: Info Opinion Weight
weights = info [Personal --> weight 0.6,Expert --> weight 0.4]
```

## Normalizing Mappings

Now we assign the valence information to the various attributes of `Feature` (a high price is bad, a high MPG is good). Since this semantic information cannot be inferred automatically, we have to provide it explicitly, which we do by assigning a so-called ``valence`` to each attribute indicating whether large numbers actually mean a positive value contribution, which is the case for `MPG` and `Safety` but not for `Price`.

```haskell
instance Valence Feature where
  valence Price = False
  valence _     = True

instance Valence Opinion
instance Valence Weight
```
To facilitate a comparison between the various attributes of `Feature` (like `Price`, `MPG`, and `Safety`), we can normalize all attributes by mapping them to values in a common numeric interval such as 0..100 where larger numbers represent better values. This normalization is achieved by the function `valuation`. The resulting type `Val` is a type synonym for `Info` but carries only normalized values.

```haskell
v3CarF :: Val Car Feature
v3CarF = valuation threeCars

> valuation threeCars
{Honda ->  {Price -> 31.2, MPG -> 32.6, Safety -> 34.6},
 BMW ->    {Price -> 29.5, MPG -> 34.8, Safety -> 32.2},
 Toyota -> {Price -> 39.3, MPG -> 32.6, Safety -> 33.2}}
```

## Selecting the Best Car (Priority Synthesis)
Finally, we can find the best car to buy by multiplying the two nested mappings, `carFeatures` and `featureOpinions` using the `extendBy` function provided by our DSL. This essentially amounts to a matrix multiplication (which is how it is defined in AHP). To prepare the extension we convert the valuation of car features into one that wraps the feature records in a singleton tuple.

```haskell
featureVal :: Val Car (OneTuple Feature)
featureVal = mkOneTuple (valuation carFeatures)

carOpinions :: Val Car (Feature,Opinion)
carOpinions = featureVal `extendBy` featureOpinions 

carsW :: Val Car (Feature,Opinion,Weight)
carsW = carOpinions `extendBy` weights

```
We can also generate carsW in one go as shown below:

```haskell
carsW :: Val Car (Feature,Opinion,Weight)
carsW = featureVal `extendBy` featureOpinions`extendBy` weights
```
By computing the total of the valuation we obtain the final verdict about how the cars' values compare according to the model. Here Honda edges out BMW marginally.  

```haskell
> total carsW
{Honda -> 50.36, BMW -> 49.64}
```
