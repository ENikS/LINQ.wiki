Groups results by contiguous keys.

## Syntax
```
ChunkBy(keySelect, [[elementSelector], resultSelector])
```

### Parameters

#### keySelect 
A function to extract a key from an element

#### elementSelector 
A transform function to produce a result element value from each element

#### resultSelector 
A function to transform the final accumulator value into the result value.

### Return Value
An Enumerable that contains grouped elements from the source sequence.


## Remarks


## Example
The following example shows how to group elements into chunks that represent subsequences of contiguous keys. For example, assume that you are given the following sequence of key-value pairs:

| Key | Value |
| --- | ----- |
   A  | We    
   A  | think 
   A  | that  
   B  | Linq  
   C  | is    
   A  | really
   B  | cool  
   B  | !     

The following groups will be created in this order:

1. We, think, that
2. Linq
3. is
4. really
5. cool, !

```javascript

```
[Try it out](https://tonicdev.com/eniks/linq-chunkby)