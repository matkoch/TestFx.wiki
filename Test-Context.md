
When testing an action with a `Specify` call, all `Given` and `It` calls will automatically have access to various data related to the execution of the action:

| Property    | Description                                                            |
|-------------|------------------------------------------------------------------------|
| `Subject`   | Subject instance if testing instance types                             |
| `Result`    | Result of non-void actions                                             |
| `Exception` | Exception thrown by the action                                         |
| `Duration`  | Duration of executing the action                                       |
| `Vars`      | Local variables defined through `GivenVars`                            |
| `Sequence`  | Current sequence defined through `WithSequences` or `WithPermutations` |

Note that no additional assignment or catching is required to access `Result` and `Exception`.