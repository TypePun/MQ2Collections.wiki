# Stack
A [stack](https://en.wikipedia.org/wiki/Stack_(abstract_data_type)) is a last-in, first-out data structure. Items inserted (`Push`ed) are placed on the 'top' of the queue. Items removed (`Pop`ped) are also removed from the 'top'.

***

## Declaring a stack
`/declare s stack`

The type name is case sensitive. That is, `stack` will work, but `Stack`, `STACK` or any other permutation will not create the type.

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Count | None | Integer | Number of items inserted onto the stack.
Push | String | Bool | True if the item was pushed successfully. |
Pop | None | String | False is returned if IsEmpty is true.
IsEmpty | None | Bool | True if Count = 0, False otherwise.
Peek | None | String | False is returned if IsEmpty is true.

## Example usage
```
Sub StackTest
    /declare s stack

    /echo 'Starting Stack Test'
    /echo 'Stack is Empty: ${s.IsEmpty}'
    
    | Push entries on the stack and pop them off.
    | Note: entries are inserted (Pushed) in and removed
    | (Popped) in reverse order. That is, Pushing A, B, C, D, E
    | and then Popping them will return E, D, C, D, A.

    /echo 'Pushing items onto the Stack.'
    /if (!${s.Push[A]}) {
    	/echo 'Stack Push of A failed.'
	/endmacro
    }
    /if (!${s.Push[B]}) {
    	/echo 'Stack Push of B failed.'
	/endmacro
    }
    /if (!${s.Push[C]}) {
    	/echo 'Stack Push of C failed.'
	/endmacro
    }
    /if (!${s.Push[D]}) {
    	/echo 'Stack Push of D failed.'
	/endmacro
    }
    /if (!${s.Push[E]}) {
    	/echo 'Stack Push of E failed.'
	/endmacro
    }

    /declare count int
    /varset count ${s.Count}
    /if (${count} != 5) {
    	/echo 'Stack count is: ${count} and should be 5.'
	/endmacro
    }

    /echo 'Stack is Empty: ${s.IsEmpty}'
    
    | Peek at the top item:
    /echo 'Top item is: ${s.Peek}'
    
    | Pop items off the stack.

    /echo 'Popping item off stack: ${s.Pop}'
    /echo 'Popping item off stack: ${s.Pop}'
    /echo 'Popping item off stack: ${s.Pop}'
    /echo 'Popping item off stack: ${s.Pop}'
    /echo 'Popping item off stack: ${s.Pop}'

    /echo 'Stack is Empty: ${s.IsEmpty}'
    /echo 'Ending Stack Test'
    
    /return
```
## Notes
* `Pop` decreases `Count` by 1 unless `IsEmpty` is true.
* `Push` increases `Count` by 1. `IsEmpty` will never be true after calling `Push`.
* `Peek` retrieves the last element `Push`ed onto the stack. `Count` is not modified by calling `Peek`.








