# Object

Since there is no concept of generics in golang yet, `Object`(equals to `interface{}`) is defined to represent the element in collection. An element must be converted to `Object` before added to the collection, and can be converted to its real type by type assertions after removed. An object may represent an element of any type, so a collection may contain different types of elements (not suggested).

# Collection

The interfaces of commonly used collection types are defined in `collection.go`, such as list, map, and so on. Most collections are belong to linear collection except Map (shown on the next Page). These interfaces and their implements are as follows:

| Interface | Implement |
| :-: | :-: |
| List | ArrayList, LinkedList |
| Stack | LinkedList |
| Queue | LinkedList, PriorityQueue |
| Deque | LinkedList, ArrayDeque |
| Set | HashSet |
| SortedSet | SortedSet |
| SortedMap | SkipListMap |

# ArrayList



# LinkedList

# PriorityQueue

# ArrayDeque

# HashSet

# SortedSet