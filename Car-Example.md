Imagine you want to buy a new car and are trying to decide between, say, a Honda CRV and a BMW X1. If the comparison is based on only one attribute, such as price or fuel economy, the decision is easy, at least if the attribute is measured with values from a type with a total order. More realistically, however, the decision must take into account several different attributes that cannot be directly compared with one another. 

For our example let's assume that we want to base our decision on price, fuel economy, and safety rating, which are all measured in different units (money, miles-per-gallon, and a number between 1 and 10, respectively).

We begin by doing appropriate imports first. 

`{-# LANGUAGE DeriveAnyClass #-}`

`import Encoding.Record`

`import Encoding.Info`

`import Encoding.Valuation`

`import Data.Tuple.OneTuple (OneTuple(..))`

`import Explanation.SensitivityAnalysis`

`import Explanation.SensDataType`

we define the appropriate data types:

`data Car     = Honda | BMW | Toyota  deriving (Eq,Ord,Show,Enum,Bounded,Set)`

`data Feature = Price | MPG | Safety deriving (Eq,Ord,Show,Enum,Bounded,Set)`

`data Opinion = Personal | Expert deriving (Eq,Ord,Show,Enum,Bounded,Set)`

`data Weight  = Weighted deriving (Eq,Ord,Show,Enum,Bounded,Set)`

