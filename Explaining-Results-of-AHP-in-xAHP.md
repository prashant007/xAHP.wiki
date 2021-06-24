We can try to explain the outcome of the AHP with xAHP DSL. 

## Counterfactual Reasoning
Let us generate carOpinions as shown below. Here both personal and expert preferences are given equal weights. Clearly, Honda is the preferred brand of car over BMW. 

```haskell
featureVal :: Val Car (OneTuple Feature)
featureVal = mkOneTuple (valuation carFeatures)

carOpinions :: Val Car (Feature,Opinion)
carOpinions = featureVal `extendBy` featureOpinions

> carOpinions
{Honda -> 
  {(Price,Personal)  -> 25.71, (Price,Expert)  -> 15.43
   (MPG,Personal)    -> 14.52, (MPG,Expert)    -> 24.19,
   (Safety,Personal) -> 10.37, (Safety,Expert) -> 10.37},
 BMW -> 
  {(Price,Personal)  -> 24.29, (Price,Expert)  -> 14.57,
   (MPG,Personal)    -> 15.48, (MPG,Expert)    -> 25.81,
   (Safety,Personal) -> 9.63,  (Safety,Expert) -> 9.63}}

> total carOpinions
{Honda -> 100.59, BMW -> 99.41}
```
### What happens if we only use personal or expert preferences to make a decision?

To see how the cars compare exclusively under our personal or the expert view, we can project the valuation onto specific attributes in the `Opinion` dimension, which produces either one of the two columns of carOpinion}. Of course, we can also compute the totals for those projections to see the effect of the different weightings. We can observe that the personal weighting slightly favors the Honda whereas the expert weighting slightly favors the BMW. We can also see that the difference between the two cars under the personal valuation is slightly larger than under the expert valuation, which is consistent with the result of total carOpinions.

```haskell
> total $ only Personal carOpinions
{Honda -> 50.60, BMW -> 49.40}

> total $ only Expert carOpinions 
{Honda -> 49.99, BMW -> 50.01}
```
## Minimal Explanations

Consider the overall decision to buy Honda arrived at after weighing the personal and expert choices as shown below. 

```haskell
weight :: a -> [(Weight,a)]
weight x = [Weighted --> x]

carsW :: Val Car (Feature,Opinion,Weight)
carsW = carOpinions `extendBy` info [
           Personal --> weight 0.6,Expert --> weight 0.4]

> total carsW
{Honda -> 50.36, BMW -> 49.64}
```
### What is the minimal sufficient explanation for selecting Honda over BMW?
