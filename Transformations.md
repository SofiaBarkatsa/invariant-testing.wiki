# Transformations

Percentage p%
p% chance of transforming the initial constraints. That leaves us with a 100%-p% chance of leaving a constraint unchanged.
That happens regardless of the transformation mode (stronger or weaker)

## Stronger Transformations

* Assume False
Instead of having assume(/*constraint*/) we add assume(false)

* Inequality to Equality
In case the constraint is an inequality (x<=a) we turn it into (x=a)

* Inequality to Strict Inequality
In case the constraint is an inequality (x<=a) we turn it into (x<a)

* Change the Constant
In case the constraint is an inequality  (x<=a) we change the constant part by subtracting a positive number n.
x <= a   ->  x <= a-n


## Weaker Transformations

* Drop Constraint
We do not add an assumption for this constraint.

* Equality to Inequality 
In case the constraint is an equality (x=a) we turn it into (x<=a)

* Change the Constant
In case the constraint is an inequality  (x<=a) we change the constant part by adding a positive number n.
x <= a   ->  x <= a+n

