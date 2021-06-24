Imagine you want to buy a new car and are trying to decide between, say, a Honda CRV and a BMW X1. If the comparison is based on only one attribute, such as price or fuel economy, the decision is easy, at least if the attribute is measured with values from a type with a total order. More realistically, however, the decision must take into account several different attributes that cannot be directly compared with one another. 

For our example let's assume that we want to base our decision on price, fuel economy, and safety rating, which are all measured in different units (money, miles-per-gallon, and a number between 1 and 10, respectively).

We begin by doing appropriate imports first. 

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
we define the appropriate data types:

```haskell
data Car     = Honda | BMW | Toyota deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Feature = Price | MPG | Safety deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Opinion = Personal | Expert deriving (Eq,Ord,Show,Enum,Bounded,Set)
data Weight  = Weighted deriving (Eq,Ord,Show,Enum,Bounded,Set)
```

```haskell
instance Valence Feature where
  valence Price = False
  valence _     = True

instance Valence Opinion
instance Valence Weight
```



Now we can map carFeatures to opinions:

```haskell
carFeatures :: Info Car Feature
carFeatures = info [Honda --> [Price --> 34000, MPG --> 30, Safety --> 9.8],
                    BMW   --> [Price --> 36000, MPG --> 32, Safety --> 9.1]]

vCarF :: Val Car Feature
vCarF = valuation carFeatures
```

```haskell
threeCars :: Info Car Feature
threeCars = carFeatures `union`
            info [Toyota --> [Price --> 27000, MPG --> 30, Safety --> 9.4]]

v3CarF :: Val Car Feature
v3CarF = valuation threeCars
```

```haskell
featureOpinions :: Info Feature Opinion
featureOpinions = info [Price  --> [Personal --> 5, Expert --> 3],
                        MPG    --> [Personal --> 3, Expert --> 5],
                        Safety --> [Personal --> 2, Expert --> 2]]

featureVal :: Val Car (OneTuple Feature)
featureVal = mkOneTuple vCarF

carOpinions :: Val Car (Feature,Opinion)
carOpinions = featureVal `extendBy` featureOpinionsrs
```



