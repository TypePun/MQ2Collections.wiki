# MapIterator
A mapiterator implements a forward [iterator](https://en.wikipedia.org/wiki/Iterator) over the [map](https://github.com/TypePun/MQ2Collections/wiki/Map:-associate-a-unique-key-with-a-value) type. A forward iterator is an iterator that can only be incremented. Invoking `Advance` on the iterator will position the iterator on the next element with a value lexicographically greater than the current element. If there is no next element, the iterator will be positioned on the end of the map and `IsEnd` will be true.
***

## Declaring a mapiterator
`/declare mi mapiterator`

The type name is case sensitive. That is, `mapiterator` will work, but `MapIterator`, `MAPITERATOR` or any other permutation will not create the type.

## Acquiring a mapiterator
mapiterators are reference types and are initialized by invoking either the `First` or `Find` methods on a map.

## Methods
Name | Arguments | Returns | Comments
--- | --- | --- | ---
Reset | None | Bool | Positions the iterator to the start of the map. True is always returned.
Advance | None | Bool | The iterator is moved to the next item in the map, if one exists. True is returned if the iterator was advanced and False otherwise.
IsEnd | None | Bool | True if the iterator is at the end of the map.
Value | None | String | Returns the element of the map under the iterator.
Key | None | String | Returns the unique key for the element of the map under the iterator.

## Example usage
```

```
## Notes
* If `Advance` returns False, `IsEnd` will be True.
* If `IsEnd` is True, then `Value` is undefined.