# Stack
A [stack](https://en.wikipedia.org/wiki/Stack_(abstract_data_type)) is a last-in, first-out data structure.

***

## Declaring a stack
`/declare s stack`

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Count | None | Int | Number of items inserted onto the stack.
Push | String | None |
Pop | None | String | False is returned if IsEmpty is true.
IsEmpty | None | Bool | True if Count = 0, False otherwise.
Peek | None | String | False is returned if IsEmpty is true.

## Notes
* `Pop` decreases `Count` by 1 unless `IsEmpty` is true.
* `Push` increases `Count` by 1. `IsEmpty` will never be true after calling `Push`.
* `Peek` retrieves the last element `Push`ed onto the stack. `Count` is not modified by calling `Peek`.








