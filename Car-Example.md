Imagine you want to buy a new car and are trying to decide between, say, a Honda CRV and a BMW X1. If the comparison is based on only one attribute, such as price or fuel economy, the decision is easy, at least if the attribute is measured with values from a type with a total order. More realistically, however, the decision must take into account several different attributes that cannot be directly compared with one another. 

For our example let's assume that we want to base our decision on price, fuel economy, and safety rating, which are all measured in different units (money, miles-per-gallon, and a number between 1 and 10, respectively).


***

data Car     = Honda | BMW | Toyota

data Feature = Price | MPG | Safety 


***
