# ConcurrentLazyDictionary(*TKey*, *TValue*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Dictionary with lazy values initialization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.ConcurrentLazyDictionary(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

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
Initiailze instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor_1">ConcurrentLazyDictionary(TKey, TValue)(Func(TKey, TValue), IEqualityComparer(TKey))</a></td><td>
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
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AsArray__1">AsArray(KeyValuePair(TKey, TValue))</a></td><td>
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
Returns first element, or specified *defaultValue*, if sequence is empty.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Flatten__1">Flatten(KeyValuePair(TKey, TValue))</a></td><td>
Returns a flattened sequence from a graph or hierarchy of elements by using the specified children selector.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Index__1">Index(KeyValuePair(TKey, TValue))</a></td><td>
Associates an index to each element of the source sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2">IntersectBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2_1">IntersectBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_StringExtensions_Join__1">Join(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Concatenates the members of a collection.
 (Defined by <a href="T_CodeJam_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_StringExtensions_Join__1_1">Join(KeyValuePair(TKey, TValue))(String)</a></td><td>Overloaded.  
Concatenates the members of a collection, using the specified separator between each member.
 (Defined by <a href="T_CodeJam_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_17">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_3">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_19">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_4">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_20">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_5">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_21">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_18">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_2">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__1_1">MaxItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__2">MaxItem(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxItem__2_1">MaxItem(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_17">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_3">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_19">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_4">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_20">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_5">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_21">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_18">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_2">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__1_1">MinItem(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__2">MinItem(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinItem__2_1">MinItem(KeyValuePair(TKey, TValue), TValue)(Func(KeyValuePair(TKey, TValue), TValue), IComparer(TValue))</a></td><td>Overloaded.  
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
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1">ToHashSet(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1_1">ToHashSet(KeyValuePair(TKey, TValue))(IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1">TopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1_1">TopoSort(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2">TopoSort(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2_1">TopoSort(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), IEnumerable(KeyValuePair(TKey, TValue))), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToStrings__1">ToStrings(KeyValuePair(TKey, TValue))</a></td><td>
Returns string representations of *source* items.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Union__1">Union(KeyValuePair(TKey, TValue))</a></td><td>
Produces the set union of two sequences by using the default equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2">UnionBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2_1">UnionBy(KeyValuePair(TKey, TValue), TKey)(IEnumerable(KeyValuePair(TKey, TValue)), Func(KeyValuePair(TKey, TValue), TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr></table>&nbsp;
<a href="#concurrentlazydictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks
Thread safe.

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />