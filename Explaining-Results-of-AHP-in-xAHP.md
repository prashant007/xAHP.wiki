Complete Souce Code - _**Examples/Car.hs**_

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

> carsW
{Honda ->
    {(Price, Personal,Weighted) -> 15.43,
     (MPG,   Personal,Weighted) ->  8.71,
     (Safety,Personal,Weighted) ->  6.22, 
     (Price, Expert,  Weighted) ->  6.17, ...},
 BMW ->   
    {(Price, Personal,Weighted) -> 14.57,
     (MPG,   Personal,Weighted) ->  9.29,
     (Safety,Personal,Weighted) ->  5.78,
     (Price, Expert,  Weighted) ->  5.83, ...}

> total carsW
{Honda -> 50.36, BMW -> 49.64}
```
### What is the minimal sufficient explanation for selecting Honda over BMW?

The first thing we notice is that the dimension `Weight` in `carsW` does not contribute anything to distinguishing between different attributes, because it has only one attribute `Weighted`. Its sole purpose (stemming from the AHP approach) is to consolidate the valuations into a normalized range between 0 and 100. We can simplify the attribute structure and shrink the dimensional space by simply removing the `Weight` dimension while keeping the values.

```haskell
> let cars = shrinkVal carsW :: Val Car (Feature,Opinion)
{Honda -> 
   {(Price,Personal)  -> 15.43, (Price,Expert)  ->  6.17,
    (MPG,Personal)    ->  8.71, (MPG,Expert)    ->  9.68,
    (Safety,Personal) ->  6.22, (Safety,Expert) ->  4.15},
 BMW ->   
   {(Price,Personal)  -> 14.57, (Price,Expert)  ->  5.83,
    (MPG,Personal)    ->  9.29, (MPG,Expert)    -> 10.32,
    (Safety,Personal) ->  5.78, (Safety,Expert) ->  3.85}}
```

We can put all the information together into a function `explain` that determines the two best choices in a valuation and compares them via a critical set of attributes. The output of `explain` for our car example looks like below. The explanation says that the total positive value attributed to the personal opinion about price and safety is enough to overcome the negative value that results from the personal and expert opinion about the fuel efficiency.

```haskell
> explain cars :: Explanation Car (Feature,Opinion)
Honda is the best option; it is better than BMW because
{(Price,Personal), (Safety,Personal)}:1.30 > 
  |{(MPG,Personal), (MPG,Expert)}:-1.23|
```

## Focused Explanations

We can also ask directly for an explanation of the decision that is focused just on features.

```haskell
> explain $ focus cars :: Explanation Car Feature
Honda is the best option; it is better than BMW because
{Price, Safety} : 1.94 > |{MPG} : -1.23|
```
Similarly, we can focus only on opinions.

```
> explain $ focus cars :: Explanation Car Opinion
Honda is the best option; it is better than BMW because
{Personal} : 0.72 > |{Expert} : -0.01|
```
The above explanation says that the personal opinions play an overwhelming role in the decision of slecting Honda over BMW.

We can also analyze the impact of a specific dimension on the decision. The function `factor` computes the impact of the different attributes in one specific dimension on the valuation. 
```haskell

> let vd = diff cars Honda BMW   -- value difference between Honda and BMW
      honda:_ = mds vd

> factor honda :: Factor Feature Opinion
{Price -> 66% {Personal -> 100%}, 
 Safety -> 34% {Personal -> 100%}}
```
The factor perspective on the MDS tells us that the price is about 2/3 responsible for selecting the Honda, and the safety rating counts for 1/3 of the decision, where for both of these aspects we only need to take into account the personal judgment, and the expert opinion doesn't really matter. In this case, since we only have 2 dimensions to work with, the focus on \prog{Opinion} gives us the same information in a slightly different form.

```haskell
> factor honda :: Factor Opinion Feature
{Personal -> 100% {Price -> 66%, Safety -> 34%}}
```

We can apply the same scrutiny to the attribute set of the runner-up, which is called the `barrier` of the value difference `vd`.

```haskell
> let bmw = barrier vd
{(MPG,Personal) -> -0.58, (MPG,Expert) -> -0.65}

> factor bmw :: Factor Feature Opinion
{MPG -> 100% {Personal -> 47%, Expert -> 53%}}
```

We observe that `MPG` is the only attribute in favor of the BMW and that its value is the result of 47% of `Personal` opinion and 53% of `Expert` opinion. Again, we can obtain the same information in a different format by switching the focus from `Feature` to `Opinion`.