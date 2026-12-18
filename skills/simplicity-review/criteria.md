# Review criteria

## Data

Check that updates to shared data return a new value. Check that they copy each path to a nested value that changes.
Check that code protects the values it gives to callers that can change them.
Check that local changes only change values that nothing else shares.
Check aliases before you trust a mutability annotation.

## Calculations

Class a call as a calculation only if it uses explicit inputs or immutable constants. Check that it does not read external values that can change or cause side effects.

Keep this class when an action calls a calculation. Mark calls that you cannot classify.

## Actions

Check if the result or effect changes with the time or number of calls. Check reads of mutable values, input and output, time, and randomness.
Inspect default arguments, getters, callbacks, and injected objects for hidden effects.
Check where a call uses a service that can cause effects, not only where it receives the service.

When an action moves, check the scope of locks, transactions, retries, and cancellation.
Check order, rate, errors, and concurrent calls.
Record intentional changes and unresolved risks.
