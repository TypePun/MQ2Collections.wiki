## Welcome to the MQ2Collections wiki!

### What is this?
MQ2Collections is a Macroquest2 ([MQ2](http://macroquest2.com)) plugin. The plugin creates a number of collection types for MQ2 scripts. Out of the box MQ2 supports one collection: the array. Macroquest2 [arrays](https://www.macroquest2.com/includes/wassup/manual.php#refarray) are frequently used in scripts to model lists, sets and other more natural data structures. When used in this way, the underlying intent can be lost to the reader.

### Why did I write it?
My motivation in writing this plugin was to expose more powerful and natural data structuring tools to script writers. With these tools, script writers will be able to express solutions that solve the problem they want to solve rather than organizing data and building data structures.

### What types are available?
The current release makes available the following data structures: the [stack](https://github.com/TypePun/MQ2Collections/wiki/Stack---a-last-in,-first-out-data-structure), [set](https://github.com/TypePun/MQ2Collections/wiki/Set:-a-collection-of-unique,-unordered-values), [list](https://github.com/TypePun/MQ2Collections/wiki/List:-a-flexible-sequence-of-items), [queue](https://github.com/TypePun/MQ2Collections/wiki/Queue:-a-first-in,-first-out-data-structure) and [map](https://github.com/TypePun/MQ2Collections/wiki/Map:-associate-a-unique-key-with-a-value). Iterators over the set, list and map are also provided. For those familiar with the [C++ Standard Template Library (STL)](https://en.wikipedia.org/wiki/Standard_Template_Library), the types and their semantics should seem natural. If they do not, please let me know.

### Limitations
At present, the collections hold strings. That is, if you want to store an integer, floating point value or an object, you have to first convert it (or serialize it) as a string.
