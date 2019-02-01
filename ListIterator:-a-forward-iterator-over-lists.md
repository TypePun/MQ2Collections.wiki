# ListIterator
A listiterator implements a forward [iterator](https://en.wikipedia.org/wiki/Iterator) over the [list](https://github.com/TypePun/MQ2Collections/wiki/List:-a-flexible-sequence-of-items) type. A forward iterator is an iterator that can only be incremented. Invoking `Advance` on the iterator will position the iterator on the next element in the list. Elements in a list are identified by position. The positions have ordinals in the range 0 to `Count` -1. If there is no next element, the iterator will be positioned on the end of the list and `IsEnd` will be true.
***

## Declaring a listiterator
`/declare li listiterator`

The type name is case sensitive. That is, `listiterator` will work, but `ListIterator`, `LISTITERATOR` or any other permutation will not create the type.

## Acquiring a listiterator
listiterators are reference types and are initialized by invoking either the `First` or `Find` methods on a list.

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Reset | None | Bool | Positions the iterator to the start of the list. True is always returned.
Advance | None | Bool | The iterator is moved to the next item in the list, if one exists. True is returned if the iterator was advanced and False otherwise.
IsEnd | None | Bool | True if the iterator is at the end of the list.
Value | None | String | Returns the element of the list under the iterator.

## Example usage
```
```
## Notes
* If `Advance` returns False, `IsEnd` will be True.
* If `IsEnd` is True, then `Value` is undefined.