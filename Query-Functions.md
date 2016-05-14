# Filtering Queries
## where
Same as *Where* in LINQ to Objects.

* where(bool predicate(T))  
    Filter elements based on the *predicate*.  
    *predicate* is called with each element. The elements is filtered if it returns false.  
    ```javascript
    Enumerable.from([10,20,30]).where("_ <= 20"); // => [10, 20]
    ```

* where(bool predicate(T, int))  
    *predicate* can take index as 2nd argument.

* where(bool predicate(T, int, args\*), args\*)  
    All arguments are passed to *predicate*.

## distinct
Same as *Distinct* in LINQ to Objects.

* distinct()  
    Remove all duplicated elements.  
    ```javascript
    Enumerable.from([1,1,2,2.0,3]).distinct(); // => [1,2,2.0,3]
    ```

* distinct(String keySelector(T))  
    *keySelector* is called with each element and returns string which is used to compare elements.  
    ```javascript
    Enumerable.from(1,1,2,2.0,3).distinct("(string)_"); // => [1,2,3]
    ```

* distinct(String keySelector(T, args\*), args\*)  
    All arguments are passed to *keySelector*.

## skip
Same as *Skip* in LINQ to Objects.

* skip(int count)  
    Skip the specified number of elements.  
    ```javascript
    Enumerable.from(1,2,3,4).skip(2); // => [3,4]
    ```

## skipWhile
Same as *SkipWhile* in LINQ to Objects.

* skipWhile(bool predicate(T))  
    Skip elements while *predicate* returns false.  
    *predicate* is called with each element.  
    ```javascript
    Enumerable.from(1,2,3,4).skipWhile("_ != 3"); // => [3,4]
    ```

* skipWhile(bool predicate(T, int))  
    *predicate* can take index as 2nd argument.

* skipWhile(bool predicate(T, int, args\*), args\*)  
    All arguments are passed to *predicate*.

## take
Same as *Take* in LINQ to Objects.

* take(int count)  
    Take only the specified number of elements. The left elements are ignored.  
    ```javascript
    Enumerable.from(1,2,3,4).take(2); // => [1,2]
    ```

## takeWhile
Same as *TakeWhile* in LINQ to Objects.

* takeWhile(bool predicate(T))  
    Take elements while *predicate* returns true.  
    *predicate* is called with each element.  
    ```javascript
    Enumerable.from(1,2,3,4).takeWhile("_ != 3"); // => [1, 2]
    ```

* takeWhile(bool predicate(T, int))  
    *predicate* can take index as 2nd argument.

* takeWhile(bool predicate(T, int, args\*), args\*)  
    All arguments are passed to *predicate*.

# Projection Queries
## select
Same as *Select* in LINQ to Objects.

* select(T2 selector(T))  
    Transform each element.  
    *selector* is called with each element and returns transformed new element.  
    ```javascript
    Enumerable.from([10,20,30]).select("_ * 2"); // => [20, 40, 60]
    ```

* select(T2 selector(T, int))  
    *selector* can take index as 2nd argument.

* select(T2 selector(T, int, args\*), args\*)  
    All arguments are passed to *selector*.

## selectMany
Same as *SelectMany* in LINQ to Objects.

* selectMany(TCollection\[\] collectionSelector(T))  
    Flatten each sequences which *collectionSelector* returns.  
    *collectionSelector* is called with each element and returns sequence which will be flattened.  
    ```javascript
    Enumerable.from([[10,20,30], [1,2]]).selectMany("_"); // => [10, 20, 30, 1, 2]
    ```

* selectMany(TCollection\[\] collectionSelector(T, int))  
    *collectionSelector* can take index as 2nd argument.

* selectMany(TCollection\[\] collectionSelector(T), TResult resultSelector(T, TCollection))  
    *resultSelector* is called with each element of the sequence which *collectionSelector* returns.  
    Its 1st argument is the same as *collectionSelector*'s argument and 2nd argument is each element.  
    ```javascript
    Enumerable.from([
            %[ name:"a", data:[1,2] ],
            %[ name:"b", data:[10,20,30] ]
        ]).selectMany("_.data", "_.name + ':' + _2");
    // => ["a:1", "a:2", "b:10", "b:20", "b:30"]
    ```

* selectMany(TCollection\[\] collectionSelector(T, int), TResult resultSelector(T, TCollection))  
    *collectionSelector* can take index as 2nd argument.

* selectMany(TCollection\[\] collectionSelector(T, int, args\*), TResult resultSelector(T, TCollection, args\*), args\*)  
    All arguments are passed to *collectionSelector* and *resultSelector*.

## scan
Same as *Scan* in Interactive Extensions.

* scan(T accumulator(T, T))  
    Accumulate values in sequence while returning processing values.
    *accumulator* is called with accumulated value and each element and returns next accumulated value.  
    The first element of sequence is used as initial accumulated value.  
    ```javascript
    Enumerable.from("abcd").scan("_ + _2"); // => ["ab", "abc", "abcd"]
    ```

* scan(T accumulator(T, T, args\*), args\*)  
    All arguments are passed to *accumulator*.

## scanWithSeed
Same as *Scan* in Interactive Extensions.

* scanWithSeed(T seed, T accumulator(T, T))  
    Almost the same as *scan* but *seed* can be specified.  
    *seed* is used as initial accumulated value.  
    ```javascript
    Enumerable.from("abcd").scanWithSeed("", "_ + _2"); // => ["a", "ab", "abc", "abcd"]
    ```

* scanWithSeed(T seed, T accumulator(T, T, args\*), args\*)  
    All arguments are passed to *accumulator*.

# Concatenating Queries
## startsWith
Same as *StartWith* in Interactive Extensions.

* startWith(values\*)  
    Insert specified values at the head of sequence  
    ```javascript
    Enumerable.from([1,2,3]).startWith(-1,0); // => [-1,0,1,2,3]
    ```

## concat
Same as *Concat* in LINQ to Objects.

* concat(T\[\] second)  
    Concatenate specified sequence.  
    ```javascript
    Enumerable.from([1,2,3]).concat([4,5]); // => [1,2,3,4,5]
    ```

## zip
Same as *Zip* in LINQ to Objects.

* zip(TSecond\[\] second, TResult resultSelector(T, TSecond))  
    Merge specified sequence.  
    *resultSelector* is called with two elements - former is in sequence itself and latter is in specified sequence - and returns merged new element.  
    If the length of two elements differ, the extra elements in longer sequence are ignored.  
    ```javascript
    Enumerable.from([1,2,3]).zip([4,5,6], "[_, _2]"); // => [[1,4], [2, 5], [3,6]]
    Enumerable.from([1,2,3]).zip([4,5], "[_, _2]"); // => [[1,4], [2, 5]]
    ```

* zip(TSecond\[\] second, TResult resultSelector(T, TSecond, args\*), args\*)  
    All arguments are passed to *resultSelector*.

## defaultIfEmpty
Same as *DefaultIfEmpty* in LINQ to Objects.

* defaultIfEmpty(T defualtValue)  
    Only when the sequence is empty, insert defaultValue.  
    ```javascript
    Enumerable.from([1,2,3]).defaultIfEmpty("def"); // => [1,2,3]
    Enumerable.empty().defaultIfEmpty("def"); // => ["def"]
    ```

# Join Queries
## innerJoin
Same as *Join* in LINQ to Objects.

## groupJoin
Same as *GroupJoin* in LINQ to Objects.

## outerJoin
Alias of *groupJoin*

## Grouping Queries
## groupBy
Same as *groupBy* in LINQ to Objects.

## buffer
Same as *Buffer* in Interactive Extensions.

# Set Operational Queries
## union
Same as *union* in LINQ to Objects.

## intersect
Same as *intersect* in LINQ to Objects.

## except
Same as *except* in LINQ to Objects.

# Sorting Queries
## orderBy
Same as *orderBy* in LINQ to Objects.

## orderByDescending
Same as *orderByDescending* in LINQ to Objects.

## thenBy
Same as *thenBy* in LINQ to Objects.

## thenByDescending
Same as *thenByDescending* in LINQ to Objects.

## reverse
Same as *reverse* in LINQ to Objects.

# Element acquisition Queries
## elementAt
Same as *elementAt* in LINQ to Objects.

## elementAtOrDefault
Same as *elementAtOrDefault* in LINQ to Objects.

## first
Same as *first* in LINQ to Objects.

## firstOrDefault
Same as *firstOrDefault* in LINQ to Objects.

## last
Same as *last* in LINQ to Objects.

## lastOrDefault
Same as *lastOrDefault* in LINQ to Objects.

## single
Same as *single* in LINQ to Objects.

## singleOrDefault
Same as *singleOrDefault* in LINQ to Objects.

# Aggregation Queries
## count
Same as *count* in LINQ to Objects.

## aggregate
Same as *aggregate* in LINQ to Objects.

## aggregateWithSeed
Same as *aggregateWithSeed* in LINQ to Objects.

## average
Same as *average* in LINQ to Objects.

## max
Same as *max* in LINQ to Objects.

## min
Same as *min* in LINQ to Objects.

## sum
Same as *sum* in LINQ to Objects.

# Judgement Queries
## isEmpty
Same as *isEmpty* in LINQ to Objects.

## any
Same as *any* in LINQ to Objects.

## all
Same as *all* in LINQ to Objects.

## contains
Same as *contains* in LINQ to Objects.

## indexOf
Same as *indexOf* in linq.js.

## sequenceEqual
Same as *sequenceEqual* in LINQ to Objects.

# Conversion Queries
## toArray
## toString
## toDictionary
## toLookup

# Action Queries
## forEach
## trace
## force
