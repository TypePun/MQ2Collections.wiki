# SetIterator
A setiterator implements a forward [iterator](https://en.wikipedia.org/wiki/Iterator) over the [set](https://github.com/TypePun/MQ2Collections/wiki/Set:-a-collection-of-unique,-unordered-values) type. A forward iterator is an iterator that can only be incremented. Invoking `Advance` on the iterator will position the iterator on the next element with a value lexicographically greater than the current element. If there is no next element, the iterator will be positioned on the end of the set and `IsEnd` will be true.
***

## Declaring a setiterator
`/declare si setiterator`

The type name is case sensitive. That is, `setiterator` will work, but `SetIterator`, `SETITERATOR` or any other permutation will not create the type.

## Acquiring a setiterator
setiterators are reference types and are initialized by invoking either the `First` or `Find` methods on a set.

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Reset | None | Bool | Positions the iterator to the start of the set. True is always returned.
Advance | None | Bool | The iterator is moved to the next item in the set, if one exists. True is returned if the iterator was advanced and False otherwise.
IsEnd | None | Bool | True if the iterator is at the end of the set.
Value | None | String | Returns the element of the set under the iterator.

## Example usage
```

```
## Notes
* If `Advance` returns False, `IsEnd` will be True.
* If `IsEnd` is True, then `Value` is undefined.