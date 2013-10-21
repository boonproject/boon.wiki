Boon has three slc opeartors: slc, slc (start only), and slcEnd.

With Boon you can slice strings, arrays, TreeSet, and TreeMap.

The boon slice operators works like Python/Ruby slice notation:

``` ruby
    arr = [1, 2, 3, 4, 5, 6]
    arr[2]    #=> 3
    arr[-3]   #=> 4
    arr[2, 3] #=> [3, 4, 5]
    arr[1..4] #=> [2, 3, 4, 5]
```
``` python
    string = "foo bar" 
    string [0:3]  #'foo'
    string [-3:7] #'bar'
```

What follows is derived from  [Python's slice notation](http://stackoverflow.com/questions/509211/pythons-slice-notation):

Slice notation is pretty simple really:


The basics are:
Python
     
```python
           a[ start : end ] # items start through end-1
           a[ start : ]     # items start through the rest of the array
           a[ : end ]       # items from the beginning through end-1
           a[ : ]           # a copy of the whole array
```

Boon would (Java based) is as follows:

```java
            slc( a, start, end ) // items start through end-1
            slc( a, start )      // items start through the rest of the array
            slcEnd( a, end )     // items from the beginning through end-1
            copy( a )            // a copy of the whole array
```

The key point to remember is that the :end value represents the
first value that is not in the selected slice. So, the difference
between end and start is the number of elements selected.

The other feature is that start or end may be a
negative number, which means it counts from the end of the
 array instead of the beginning. Thus:
     *
     * <br/>
     * Python slice notation
     * <pre>
     *          a[ -1 ]    # last item in the array
     *          a[ -2: ]   # last two items in the array
     *          a[ :-2 ]   # everything except the last two items
     * </pre>
     * Boon slice notation
     * <pre>
     *          slc( a, -1)     # last item in the array
     *          slc( -2 )       # last two items in the array
     *          slcEnd( -2 )    # everything except the last two items
     * </pre>
     *
     * Python and boon are kind to the programmer
     * if there are fewer items than you ask for.
     * For example, if you ask for a[:-2] and a only contains one element,
     * you get an empty list instead of an error.
     * Sometimes you would prefer the error, so you have to
     * be aware that this may happen.
     *
     * Implemented by:
     * <pre>
     *
     * org.boon.core.primitive.Byt
     * org.boon.core.primitive.Chr
     * org.boon.core.primitive.Int (in progress)
     * org.boon.core.primitive.Lng (in progress)
     * org.boon.core.Arrays
     * org.boon.core.Strings (planned)
     * org.boon.core.StrBuf (planned)
     * org.boon.core.Lists
     * </pre>
     *
     * @see org.boon.core.primitive.Byt
     * @see org.boon.core.primitive.Chr
     * @see org.boon.core.primitive.Int
     * @see org.boon.core.Arrays
     * @see org.boon.core.Lists
     * @see org.boon.core.Maps
     * @see org.boon.core.Sets
     *
     * @see org.boon.core.primitive.Byt#slc
     * @see org.boon.core.primitive.Chr#slc
     * @see org.boon.core.primitive.Int
     * @see org.boon.core.Arrays#slc
     * @see org.boon.core.Lists#slc
     * @see org.boon.core.Maps#slc
     * @see org.boon.core.Sets#slc