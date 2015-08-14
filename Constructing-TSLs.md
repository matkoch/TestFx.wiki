SpecK is very context sensitive. For instance, ever `Given` and `It` call knows about 4 different types, that are specific to a certain test case:

| Property | Introduces through           |
|----------|------------------------------|
| Subject  | Generic argument of `Spec<>` |
| Result   | Result of `Specify` call     |
| Vars     | Result of `GivenVars` call   |
| Sequence | Results of permutation calls |