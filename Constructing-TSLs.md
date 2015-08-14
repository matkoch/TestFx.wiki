SpecK is very context sensitive. For instance, ever `Given` and `It` call knows about 4 different types, that are specific to a certain test case:

| Generic Type   | Introduced through              |
|----------------|---------------------------------|
| `TSubject`     | Generic argument of `Spec<>`    |
| `TResult`      | Result of `Specify` call        |
| `TVars`        | Result of `GivenVars` call      |
| `TSequence`    | Result of `GivenSequences` call |