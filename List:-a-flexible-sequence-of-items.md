# List
A [list, or linked list](https://en.wikipedia.org/wiki/Linked_list) is a sequence of items in which it is possible to remove items from the ends or from arbitrary positions by index. The 'front' of the list is called the `Head` and the 'rear' the `Tail`. `Item`s in the list may be indexed by ordinal position, with zero indicating the first item. The last item is indexed as the `Count` - 1th item. That is, items in the list have ordinals in the range [0 .. `Count`-1].

***

## Declaring a list
`/declare l list`

The type name is case sensitive. That is, `list` will work, but `List`, `LIST` or any other permutation will not create the type.

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Count | None | Integer | Number of items in the list.
Clear | None | Bool | Always returns true.
Contains | String | Bool | True if at least one instance of string is contained in the list and false otherwise.
Splice | None | List | Returns a copy of the original list.
Splice | Integer | List | Returns a copy of the original list from the indicated position to the end of the list.
Splice | Integer,Integer | List | Returns a copy of the original list from the position specified by the first argument for an indicated number of elements.
Index | String | Integer | Returns the ordinal position of String in the List or -1 if String can not be found.
Item | Integer | String | Returns the string at the indicated position in the list.
Insert | Integer,_Sequence_ | Bool | Insert a sequence of comma delimited strings into the source list before the ordinal indicated by Integer. True is returned if the sequence could be inserted and false otherwise.
Sort | None | True | Lexicographically orders the items. The source list is modified in place.
Reverse | None | True | Reorder the list in such a way that the 0'th item is swapped with the `Count` -1th item, the item with ordinal 1 with the `Count` -2th item, etc.
Append | _Sequence_ | True | Insert a sequence of comma delimited strings onto the tail of the list. 
Remove | String | Integer | Remove string from the input list. Return a count of how many times the item was removed.
Erase |Integer | Bool | Remove an item from the input list by position. Return true if the item was removed or false if not.
Replace | String,String | Integer | Replaces the first string with the second string in the input list. A count of the number of times the replacement was performed is returned.
First | None | ListIterator | A ListIterator is returned on the list where the current element under the iterator is the `Head` of the list if the list has elements or an empty iterator if the list is empty.
Find | String | ListIterator | A ListIterator is returned on the list where the current element under the iterator is the first item with a value equal to string if string is in the list and an empty iterator if it is not.
Head | None | String | Remove and return the current item described at position 0 in the list. False is returned if the list is empty.
Tail | None | String | Remove and return the current item described by position `Count` -1 in the list. False is returned if the list is empty.
CountOf | String | Integer | Return a count of the number of times string occurs in the list.

## Example usage
```
```
## Notes
* `Splice` returns an empty list if any arguments are invalid.
* `Splice` positions assume an origin ordinal of zero. That is, the first position in the list has position zero and the last position is `Count` - 1.
* `Splice` truncates the returned list if the number of element specified is longer than the input list.
* `Index` will return -1 if `Contains` return false.
* `Item` positions assume an origin ordinal of zero. If `Item` is supplied an argument outside of the range 0 .. `Count` -1, false will be returned.
* `Insert` will return false if a null sequence of the form 'position,' is inserted.
* `Insert` with a position of zero will insert the sequence before the current head of the list.
* `Insert` with a position equal to `Count` will be treated as an `Append`.
* `Erase` positions assume an origin ordinal of zero. If `Erase` is supplied an argument outside of the range 0 .. `Count` -1, false will be returned.