# ConcurrentLazyDictionary(*TKey*, *TValue*) Class
 

Dictionary with lazy values initialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.ConcurrentLazyDictionary(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class ConcurrentLazyDictionary<TKey, TValue> : ILazyDictionary<TKey, TValue>, 
	IReadOnlyDictionary<TKey, TValue>, IReadOnlyCollection<KeyValuePair<TKey, TValue>>, 
	IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable

```

**VB**<br />
``` VB
Public Class ConcurrentLazyDictionary(Of TKey, TValue)
	Implements ILazyDictionary(Of TKey, TValue), IReadOnlyDictionary(Of TKey, TValue), 
	IReadOnlyCollection(Of KeyValuePair(Of TKey, TValue)), IEnumerable(Of KeyValuePair(Of TKey, TValue)), 
	IEnumerable
```

**F#**<br />
``` F#
type ConcurrentLazyDictionary<'TKey, 'TValue> =  
    class
        interface ILazyDictionary<'TKey, 'TValue>
        interface IReadOnlyDictionary<'TKey, 'TValue>
        interface IReadOnlyCollection<KeyValuePair<'TKey, 'TValue>>
        interface IEnumerable<KeyValuePair<'TKey, 'TValue>>
        interface IEnumerable
    end
```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd /><dt>TValue</dt><dd /></dl>&nbsp;
The ConcurrentLazyDictionary(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor">ConcurrentLazyDictionary(TKey, TValue)(Func(TKey, TValue))</a></td><td>
Initialize instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor_1">ConcurrentLazyDictionary(TKey, TValue)(Func(TKey, TValue), IEqualityComparer(TKey))</a></td><td>
Initialize instance.</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Threading_ConcurrentLazyDictionary_2_Item">Item</a></td><td>
Gets the element that has the specified key in the read-only dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Threading_ConcurrentLazyDictionary_2_Keys">Keys</a></td><td>
Gets an enumerable collection that contains the keys in the read-only dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Threading_ConcurrentLazyDictionary_2_Values">Values</a></td><td>
Gets an enumerable collection that contains the values in the read-only dictionary.</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2_Clear">Clear</a></td><td>
Clears all created values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2_ContainsKey">ContainsKey</a></td><td>
Determines whether the read-only dictionary contains an element that has the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2_TryGetValue">TryGetValue</a></td><td>
Gets the value that is associated with the specified key.</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__1_1">AggregateOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__1">AggregateOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__2_1">AggregateOrDefault(KeyValuePair(TKey, TValue), TAccumulate)(TAccumulate, Func(TAccumulate, KeyValuePair(TKey, TValue), TAccumulate), TAccumulate)</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__2">AggregateOrDefault(KeyValuePair(TKey, TValue), TAccumulate)(TAccumulate, Func(TAccumulate, KeyValuePair(TKey, TValue), TAccumulate), Func(TAccumulate))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__3_1">AggregateOrDefault(KeyValuePair(TKey, TValue), TAccumulate, TResult)(TAccumulate, Func(TAccumulate, KeyValuePair(TKey, TValue), TAccumulate), Func(TAccumulate, TResult), TResult)</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__3">AggregateOrDefault(KeyValuePair(TKey, TValue), TAccumulate, TResult)(TAccumulate, Func(TAccumulate, KeyValuePair(TKey, TValue), TAccumulate), Func(TAccumulate, TResult), Func(TResult))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AsArray__1">AsArray(KeyValuePair(TKey, TValue))</a></td><td>
Casts the specified sequence to array if possible, or creates an array from.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AsList__1">AsList(KeyValuePair(TKey, TValue))</a></td><td>
Casts the specified sequence to <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> if possible, or creates a <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> from.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Concat__1">Concat(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Appends specified *element* to end of the collection.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Concat__1_1">Concat(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue)[])</a></td><td>Overloaded.  
Appends specified *elements* to end of the collection.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_DistinctBy__2">DistinctBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Returns a sequence with distinct elements from the input sequence based on the specified key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_DistinctBy__2_1">DistinctBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns a sequence with distinct elements from the input sequence based on the specified key and key comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ExceptBy__2">ExceptBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Produces the set difference of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ExceptBy__2_1">ExceptBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set difference of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_FirstOrDefault__1">FirstOrDefault(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Returns first element, or specified *defaultValue*, if sequence is empty.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_FirstOrDefault__1_1">FirstOrDefault(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue), Func(KeyValuePair(TKey, TValue), Boolean))</a></td><td>Overloaded.  
Returns the first element of the sequence that satisfies a condition or a specified *defaultValue* if no such element is found.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Flatten__1">Flatten(KeyValuePair(TKey, TValue))</a></td><td>
Returns a flattened sequence from a graph or hierarchy of elements by using the specified children selector.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupTopoSort__1_2">GroupTopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupTopoSort__1_3">GroupTopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2">IntersectBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2_1">IntersectBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Strings_StringExtensions_Join__1">Join(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Concatenates the members of a collection.
 (Defined by <a href="T_CodeJam_Strings_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Strings_StringExtensions_Join__1_1">Join(KeyValuePair(TKey, TValue))(String)</a></td><td>Overloaded.  
Concatenates the members of a collection, using the specified separator between each member.
 (Defined by <a href="T_CodeJam_Strings_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_6">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Byte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_17">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_12">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(SByte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_3">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_9">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_19">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_14">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_4">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_10">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_20">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_15">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_5">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_11">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_21">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_16">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_18">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_13">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Single)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_2">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_8">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Double)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_1">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_7">MaxBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Decimal)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__2">MaxBy(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__2_1">MaxBy(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_6">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Byte)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_17">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_12">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(SByte)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_3">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_9">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int16)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_19">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_14">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt16)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_4">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_10">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int32)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_20">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_15">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt32)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_5">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_11">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int64)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_21">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_16">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt64)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_18">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_13">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Single)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_2">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_8">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Double)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_1">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_7">MaxByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Decimal)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__2_1">MaxByOrDefault(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__2">MaxByOrDefault(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_6">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Byte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_17">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_12">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(SByte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_3">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_9">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_19">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_14">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_4">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_10">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_20">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_15">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_5">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_11">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_21">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_16">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_18">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_13">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Single)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_2">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_8">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Double)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_1">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_7">MinBy(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Decimal)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__2">MinBy(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__2_1">MinBy(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_6">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Byte)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_17">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_12">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(SByte)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_3">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_9">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int16)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_19">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_14">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt16)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_4">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_10">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int32)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_20">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_15">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt32)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_5">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_11">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Int64)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_21">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_16">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(UInt64)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_18">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_13">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Single)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_2">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_8">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Double)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_1">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_7">MinByOrDefault(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Nullable(Decimal)), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__2_1">MinByOrDefault(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__2">MinByOrDefault(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue), KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_OrderBy__1">OrderBy(KeyValuePair(TKey, TValue))</a></td><td>
Sorts the elements of a sequence in ascending order.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_OrderByDescending__1">OrderByDescending(KeyValuePair(TKey, TValue))</a></td><td>
Sorts the elements of a sequence in descending order.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Page__1">Page(KeyValuePair(TKey, TValue))</a></td><td>
Extracts *pageSize* elements from a sequence at a particular one-based page number.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Prepend__1">Prepend(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue))</a></td><td>Overloaded.  
Prepends specified *element* to the collection start.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Prepend__1_1">Prepend(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue)[])</a></td><td>Overloaded.  
Prepends specified *elements* to the collection start.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1">RunInParallel(KeyValuePair(TKey, TValue))(Action(KeyValuePair(TKey, TValue)), String)</a></td><td>Overloaded.  
Runs in parallel actions for provided data source.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1_1">RunInParallel(KeyValuePair(TKey, TValue))(Int32, Action(KeyValuePair(TKey, TValue)), String)</a></td><td>Overloaded.  
Runs in parallel actions for provided data source.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2">RunInParallel(KeyValuePair(TKey, TValue), TTarget)(Func(KeyValuePair(TKey, TValue), TTarget), Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_1">RunInParallel(KeyValuePair(TKey, TValue), TTarget)(Func(KeyValuePair(TKey, TValue), TTarget), Int32, Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_2">RunInParallel(KeyValuePair(TKey, TValue), TTarget)(Int32, Func(KeyValuePair(TKey, TValue), TTarget), Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_3">RunInParallel(KeyValuePair(TKey, TValue), TTarget)(Int32, Func(KeyValuePair(TKey, TValue), TTarget), Int32, Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Slice__1">Slice(KeyValuePair(TKey, TValue))</a></td><td>
Extracts *count* elements from a sequence at a particular zero-based starting index.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Split__1">Split(KeyValuePair(TKey, TValue))</a></td><td>
Splits the input sequence into a sequence of chunks of the specified size.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TakeLast__1">TakeLast(KeyValuePair(TKey, TValue))</a></td><td>
Returns a specified number of contiguous elements from the end of a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__3">ToCompositeRange(KeyValuePair(TKey, TValue), T, TKey)</a></td><td>
Converts sequence of elements to the composite range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1">ToHashSet(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1_1">ToHashSet(KeyValuePair(TKey, TValue))(IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__2">ToHashSet(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__2_1">ToHashSet(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1_2">TopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1_3">TopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2_2">TopoSort(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2_3">TopoSort(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToStrings__1">ToStrings(KeyValuePair(TKey, TValue))</a></td><td>
Returns string representations of *source* items.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Union__1">Union(KeyValuePair(TKey, TValue))</a></td><td>
Produces the set union of two sequences by using the default equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2">UnionBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2_1">UnionBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_WithIndex__1">WithIndex(KeyValuePair(TKey, TValue))</a></td><td>
Associates an index to each element of the source sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks
Thread safe.

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />