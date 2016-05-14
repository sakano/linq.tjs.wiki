# Restriction Query
## where
* where(bool predicate(T))
    ```javascript
    Enumerable.from([10,20,30]).where("_ <= 20"); // => [10, 20]
    ```

* where(bool predicate(T, int))
    ```javascript
    Enumerable.from([10,20,30]).where("_2 > 1"); // => [30]
    ```

* where(bool predicate(T, int, Args\*), Args\*)

## distinct
## skip
## skipWhile
## take
## takeWhile

# Projection Query
## select
* select(T2 selector(T))
    ```javascript
    Enumerable.from([10,20,30]).select("_ * 2"); // => [20, 40, 60]
    ```

* select(T2 selector(T, int))
    ```javascript
    Enumerable.from([10,20,30]).select("_2 + ':' + _"); // => ["0:10", "1:20", "2:30"]
    ```

* select(T2 selector(T, int, Args\*), Args\*)

## selectMany
* selectMany(T2\[\] collectionSelector(T))
    ```javascript
    Enumerable.from([[10,20,30], [1,2]]).selectMany("_"); // => [10, 20, 30, 1, 2]
    ```

* selectMany(T2\[\] collectionSelector(T, int))
    ```javascript
    Enumerable.from([[10,20,30], [1,2]])
        .selectMany("_.insert(0, 'index:' + index), _");
    // => ["index:0", 10, 20, 30, "index:1", 1, 2]
    ```

* selectMany(T2\[\](T) collectionSelector, T3 resultSelector(T, T2))
    ```javascript
    Enumerable.from([
            %[ name:"a", data:[1,2] ],
            %[ name:"b", data:[10,20,30] ]
        ]).selectMany("_.data", "_.name + ':' + _2");
    // => ["a:1", "a:2", "b:10", "b:20", "b:30"]
    ```

* selectMany(T2\[\](T, int) collectionSelector, T3 resultSelector(T, T2))

* selectMany(T2\[\](T, int, Args\*) collectionSelector, T3 resultSelector(T, T2, Args\*), Args\*)

## scan
## scanWithSeed

# Concatenation Query
## startWith
## concat
## zip
## defaultIfEmpty

# Join Query
## innerJoin
## outerJoin
## groupJoin

## Grouping
## groupBy
## buffer

# Set operation Query
## union
## intersect
## except

# Sort Query
## orderBy
## orderByDescending
## thenBy
## thenByDescending
## reverse

# Element acquisition Query
## elementAt
## elementAtOrDefault
## first
## firstOrDefault
## last
## lastOrDefault
## single
## singleOrDefault

# Aggregation Query
## count
## aggregate
## aggregateWithSeed
## average
## max
## min
## sum

# Judgement Query
## indexOf
## isEmpty
## any
## all
## contains
## sequenceEqual

# Conversion Query
## toArray
## toString
## toDictionary
## toLookup

# Other Query
## forEach

# Debug Query
## trace
## force
