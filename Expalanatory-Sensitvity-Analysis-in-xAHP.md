Complete Souce Code - _**Examples/SensitivityCar.hs**_

In addition to explaining a decision, one might also wonder how relevant or decisive a decision is, that is, how much better is the first alternative than the second (or even third)? This often leads to questions of how much specific attributes have to change for the decision to change. In the context of our car-buying scenario we might want to know, for example, by how much the price of BMW needs to be decreased such that it becomes the preferred option. Questions like this are sometimes called **sensitivity analysis queries**, which result, in this case, in a mapping of cars to associated changes in their prices that would lead to a different ranking. 

```haskell
carFeatures :: Info Car Feature
carFeatures = info [Honda --> [Price --> 34000, MPG --> 30, Safety --> 9.8],
                    BMW   --> [Price --> 36000, MPG --> 32, Safety --> 9.1],
                    Toyota--> [Price --> 27000, MPG --> 28, Safety --> 8.1]]

featureOpinions :: Info Feature Opinion
featureOpinions = info [Price  --> [Personal --> 5, Expert --> 3],
                        MPG    --> [Personal --> 3, Expert --> 5],
                        Safety --> [Personal --> 2, Expert --> 2]]


weight :: a -> [(Weight,a)]
weight x = [Weighted --> x]

weights :: Info Opinion Weight
weights = info [Personal --> weight 60,Expert --> weight 40]

carData = (carFeatures,featureOpinions,weights)
```
We also define a type class `Limit` which allows us to fix the minimum and maximum allowed value for attributes using the lowerBound (default minimum fixed to 0) and upperBound (default value fixed to maximum of int) functions respectively. For example, it doesn't make sense for the price, fuel efficiency or safaety rating to be negative. Thus, if sensitivity analysis suggests a change beyound the upper and bounds of an attribute then we can easily disregard such a change. 
 
```haskell
instance Limit Feature where
    upperBound Price = maxBound
    upperBound MPG   = 50
    upperBound Safety= 10

    lowerBound Price = 10000
    lowerBound MPG   = 10
    lowerBound Safety= 1

instance Limit Weight where
    upperBound Weighted = 100 

instance Limit Opinion
```

We can answer the question about the price change by running the following sensitivity analysis.

```haskell
> sensitivity carData (Honda,BMW) Price
{Honda -> 1085.34, BMW -> -1124.72, Toyota -> -20479.90}
```
Interestingly, a change in the price of Toyota can also swap the rankings of Honda and BMW. This is because the sum of the normalized attribute values for a given attribute should be 100. Changing the price of Toyota leads to re-normalization to enforce this condition, which leads to a change in the normalized values of Honda and BMW that may reverse their ranking. 

Of course, we can perform the sensitivity analysis with respect to any other attribute of **Feature**. For example, the following query computes the necessary changes in fuel efficiency to change the ranking.

```haskell
> sensitivity carData (Honda,BMW) MPG :: Change Car 
{Honda -> -0.92, BMW -> 0.99, Toyota -> Nothing}
```
As expected, a decrease for the Honda and an increase for BMW in that attribute can flip the ordering. The entry for Toyota shows that no change its fuel efficiency can affect a change in the ordering.

In addition to different attributes, we can perform the sensitivity analysis on other features as well. For example, we can ask ``How dependent is the current ranking on the personal opinion?'' In this case the input feature is `Opinion` and the output feature is `Feature`. While we are still trying to identify conditions for changing the ranking of the cars, we are now doing this  indirectly by changing the value of the `Opinion` feature so that the induced change in `Feature` is enough to change the car ranking. We can encode the query as shown below. 

```haskell
sensitivity carData (Honda,BMW) Personal :: Change Feature
{Price -> -3.98, MPG -> 2.95, Safety -> Nothing}
```
The result means that the car ranking changes if the weight assigned to the `Price` attribute is decreased by 3.98 or if the weight assigned to the `MPG` attribute is increased by 2.95, but no weight change to the `Safety` attribute can alter the ranking. 
