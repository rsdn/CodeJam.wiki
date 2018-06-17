# EnumValues Class
 

Holds information about enum members


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.EnumValues<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public class EnumValues : IReadOnlyCollection<EnumValue>, 
	IEnumerable<EnumValue>, IEnumerable
```

**VB**<br />
``` VB
Public Class EnumValues
	Implements IReadOnlyCollection(Of EnumValue), IEnumerable(Of EnumValue), 
	IEnumerable
```

**F#**<br />
``` F#
type EnumValues =  
    class
        interface IReadOnlyCollection<EnumValue>
        interface IEnumerable<EnumValue>
        interface IEnumerable
    end
```

The EnumValues type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_EnumValues_Count">Count</a></td><td>
Gets the count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_EnumValues_EnumName">EnumName</a></td><td>
Gets the name of the enum.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_EnumValues_EnumType">EnumType</a></td><td>
Gets the type of the enum.</td></tr></table>&nbsp;
<a href="#enumvalues-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_GetByDisplayName">GetByDisplayName</a></td><td>
Gets enum field by its display name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_GetByName">GetByName(String)</a></td><td>
Tries to get enum field by its name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_GetByName_1">GetByName(String, Boolean)</a></td><td>
Tries to get enum field by its name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_GetByValue">GetByValue</a></td><td>
Tries to get enum field by its value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_GetEnumerator">GetEnumerator</a></td><td>
Gets the enumerator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_IsDefined">IsDefined(String)</a></td><td>
Determines whether the specified enum name is defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_EnumValues_IsDefined_1">IsDefined(String, Boolean)</a></td><td>
Determines whether the specified enum name is defined.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#enumvalues-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__1_1">AggregateOrDefault(EnumValue)(Func(EnumValue, EnumValue, EnumValue), EnumValue)</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__1">AggregateOrDefault(EnumValue)(Func(EnumValue, EnumValue, EnumValue), Func(EnumValue))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__2_1">AggregateOrDefault(EnumValue, TAccumulate)(TAccumulate, Func(TAccumulate, EnumValue, TAccumulate), TAccumulate)</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__2">AggregateOrDefault(EnumValue, TAccumulate)(TAccumulate, Func(TAccumulate, EnumValue, TAccumulate), Func(TAccumulate))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__3_1">AggregateOrDefault(EnumValue, TAccumulate, TResult)(TAccumulate, Func(TAccumulate, EnumValue, TAccumulate), Func(TAccumulate, TResult), TResult)</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault__3">AggregateOrDefault(EnumValue, TAccumulate, TResult)(TAccumulate, Func(TAccumulate, EnumValue, TAccumulate), Func(TAccumulate, TResult), Func(TResult))</a></td><td>Overloaded.  
Applies an accumulator function over a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AsArray__1">AsArray(EnumValue)</a></td><td>
Casts the specified sequence to array if possible, or creates an array from.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_AsList__1">AsList(EnumValue)</a></td><td>
Casts the specified sequence to <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> if possible, or creates a <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> from.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_CombineWithNext__2">CombineWithNext(EnumValue, TResult)</a></td><td>
Combines item with next value from the sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_CombineWithPrevious__2">CombineWithPrevious(EnumValue, TResult)(Func(EnumValue, EnumValue, TResult))</a></td><td>Overloaded.  
Combines item with previous value from the sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_CombineWithPrevious__2_1">CombineWithPrevious(EnumValue, TResult)(EnumValue, Func(EnumValue, EnumValue, TResult))</a></td><td>Overloaded.  
Combines item with previous value from the sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Concat__1">Concat(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Appends specified *element* to end of the collection.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Concat__1_1">Concat(EnumValue)(EnumValue[])</a></td><td>Overloaded.  
Appends specified *elements* to end of the collection.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_DistinctBy__2">DistinctBy(EnumValue, TKey)(Func(EnumValue, TKey))</a></td><td>Overloaded.  
Returns a sequence with distinct elements from the input sequence based on the specified key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_DistinctBy__2_1">DistinctBy(EnumValue, TKey)(Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns a sequence with distinct elements from the input sequence based on the specified key and key comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__1">EmptyIfNull(EnumValue)</a></td><td>
Returns an empty instance of the collection for null values.
 (Defined by <a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ExceptBy__2">ExceptBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Produces the set difference of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ExceptBy__2_1">ExceptBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set difference of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_FirstOrDefault__1">FirstOrDefault(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Returns first element, or specified *defaultValue*, if sequence is empty.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_FirstOrDefault__1_1">FirstOrDefault(EnumValue)(EnumValue, Func(EnumValue, Boolean))</a></td><td>Overloaded.  
Returns the first element of the sequence that satisfies a condition or a specified *defaultValue* if no such element is found.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Flatten__1">Flatten(EnumValue)</a></td><td>
Returns a flattened sequence from a graph or hierarchy of elements by using the specified children selector.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupTopoSort__1_2">GroupTopoSort(EnumValue)(Func(EnumValue, IEnumerable(EnumValue)))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupTopoSort__1_3">GroupTopoSort(EnumValue)(Func(EnumValue, IEnumerable(EnumValue)), IEqualityComparer(EnumValue))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupWhile__1">GroupWhile(EnumValue)</a></td><td>
Groups items in the sequence while they have same grouping key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupWhileEquals__2">GroupWhileEquals(EnumValue, TKey)(Func(EnumValue, TKey))</a></td><td>Overloaded.  
Groups items in the sequence while they have same grouping key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupWhileEquals__2_1">GroupWhileEquals(EnumValue, TKey)(Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Groups items in the sequence while they have same grouping key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupWhileEquals__3">GroupWhileEquals(EnumValue, TItem, TKey)(Func(EnumValue, TKey), Func(EnumValue, TItem))</a></td><td>Overloaded.  
Groups items in the sequence while they have same grouping key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_GroupWhileEquals__3_1">GroupWhileEquals(EnumValue, TItem, TKey)(Func(EnumValue, TKey), Func(EnumValue, TItem), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Groups items in the sequence while they have same grouping key.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2">IntersectBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IntersectBy__2_1">IntersectBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set intersection of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IsFirst__1">IsFirst(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Checks, if *item* is first element of *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IsFirst__1_1">IsFirst(EnumValue)(EnumValue, IEqualityComparer(EnumValue))</a></td><td>Overloaded.  
Checks, if *item* is first element of *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IsLast__1">IsLast(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Checks, if *item* is last element of *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_IsLast__1_1">IsLast(EnumValue)(EnumValue, IEqualityComparer(EnumValue))</a></td><td>Overloaded.  
Checks, if *item* is last element of *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Strings_StringExtensions_Join__1">Join(EnumValue)()</a></td><td>Overloaded.  
Concatenates the members of a collection.
 (Defined by <a href="T_CodeJam_Strings_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Strings_StringExtensions_Join__1_1">Join(EnumValue)(String)</a></td><td>Overloaded.  
Concatenates the members of a collection, using the specified separator between each member.
 (Defined by <a href="T_CodeJam_Strings_StringExtensions">StringExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1">MaxBy(EnumValue)(Func(EnumValue, Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_6">MaxBy(EnumValue)(Func(EnumValue, Nullable(Byte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_17">MaxBy(EnumValue)(Func(EnumValue, SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_12">MaxBy(EnumValue)(Func(EnumValue, Nullable(SByte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_3">MaxBy(EnumValue)(Func(EnumValue, Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_9">MaxBy(EnumValue)(Func(EnumValue, Nullable(Int16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_19">MaxBy(EnumValue)(Func(EnumValue, UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_14">MaxBy(EnumValue)(Func(EnumValue, Nullable(UInt16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_4">MaxBy(EnumValue)(Func(EnumValue, Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_10">MaxBy(EnumValue)(Func(EnumValue, Nullable(Int32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_20">MaxBy(EnumValue)(Func(EnumValue, UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_15">MaxBy(EnumValue)(Func(EnumValue, Nullable(UInt32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_5">MaxBy(EnumValue)(Func(EnumValue, Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_11">MaxBy(EnumValue)(Func(EnumValue, Nullable(Int64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_21">MaxBy(EnumValue)(Func(EnumValue, UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_16">MaxBy(EnumValue)(Func(EnumValue, Nullable(UInt64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_18">MaxBy(EnumValue)(Func(EnumValue, Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_13">MaxBy(EnumValue)(Func(EnumValue, Nullable(Single)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_2">MaxBy(EnumValue)(Func(EnumValue, Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_8">MaxBy(EnumValue)(Func(EnumValue, Nullable(Double)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_1">MaxBy(EnumValue)(Func(EnumValue, Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__1_7">MaxBy(EnumValue)(Func(EnumValue, Nullable(Decimal)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__2">MaxBy(EnumValue, TValue)(Func(EnumValue, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxBy__2_1">MaxBy(EnumValue, TValue)(Func(EnumValue, TValue), IComparer(TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1">MaxByOrDefault(EnumValue)(Func(EnumValue, Byte), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_6">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Byte)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_17">MaxByOrDefault(EnumValue)(Func(EnumValue, SByte), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_12">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(SByte)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_3">MaxByOrDefault(EnumValue)(Func(EnumValue, Int16), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_9">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int16)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_19">MaxByOrDefault(EnumValue)(Func(EnumValue, UInt16), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_14">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt16)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_4">MaxByOrDefault(EnumValue)(Func(EnumValue, Int32), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_10">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int32)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_20">MaxByOrDefault(EnumValue)(Func(EnumValue, UInt32), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_15">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt32)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_5">MaxByOrDefault(EnumValue)(Func(EnumValue, Int64), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_11">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int64)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_21">MaxByOrDefault(EnumValue)(Func(EnumValue, UInt64), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_16">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt64)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_18">MaxByOrDefault(EnumValue)(Func(EnumValue, Single), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_13">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Single)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_2">MaxByOrDefault(EnumValue)(Func(EnumValue, Double), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_8">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Double)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_1">MaxByOrDefault(EnumValue)(Func(EnumValue, Decimal), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__1_7">MaxByOrDefault(EnumValue)(Func(EnumValue, Nullable(Decimal)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__2_1">MaxByOrDefault(EnumValue, TValue)(Func(EnumValue, TValue), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxByOrDefault__2">MaxByOrDefault(EnumValue, TValue)(Func(EnumValue, TValue), IComparer(TValue), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with maximum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__1">MaxOrDefault(EnumValue)()</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__1_3">MaxOrDefault(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__1_1">MaxOrDefault(EnumValue)(IComparer(EnumValue))</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__1_2">MaxOrDefault(EnumValue)(IComparer(EnumValue), EnumValue)</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__2">MaxOrDefault(EnumValue, T)(Func(EnumValue, T))</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__2_3">MaxOrDefault(EnumValue, T)(Func(EnumValue, T), T)</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__2_1">MaxOrDefault(EnumValue, T)(Func(EnumValue, T), IComparer(T))</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MaxOrDefault__2_2">MaxOrDefault(EnumValue, T)(Func(EnumValue, T), IComparer(T), T)</a></td><td>Overloaded.  
Returns maximum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1">MinBy(EnumValue)(Func(EnumValue, Byte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_6">MinBy(EnumValue)(Func(EnumValue, Nullable(Byte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_17">MinBy(EnumValue)(Func(EnumValue, SByte))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_12">MinBy(EnumValue)(Func(EnumValue, Nullable(SByte)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_3">MinBy(EnumValue)(Func(EnumValue, Int16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_9">MinBy(EnumValue)(Func(EnumValue, Nullable(Int16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_19">MinBy(EnumValue)(Func(EnumValue, UInt16))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_14">MinBy(EnumValue)(Func(EnumValue, Nullable(UInt16)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_4">MinBy(EnumValue)(Func(EnumValue, Int32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_10">MinBy(EnumValue)(Func(EnumValue, Nullable(Int32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_20">MinBy(EnumValue)(Func(EnumValue, UInt32))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_15">MinBy(EnumValue)(Func(EnumValue, Nullable(UInt32)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_5">MinBy(EnumValue)(Func(EnumValue, Int64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_11">MinBy(EnumValue)(Func(EnumValue, Nullable(Int64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_21">MinBy(EnumValue)(Func(EnumValue, UInt64))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_16">MinBy(EnumValue)(Func(EnumValue, Nullable(UInt64)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_18">MinBy(EnumValue)(Func(EnumValue, Single))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_13">MinBy(EnumValue)(Func(EnumValue, Nullable(Single)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_2">MinBy(EnumValue)(Func(EnumValue, Double))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_8">MinBy(EnumValue)(Func(EnumValue, Nullable(Double)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_1">MinBy(EnumValue)(Func(EnumValue, Decimal))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__1_7">MinBy(EnumValue)(Func(EnumValue, Nullable(Decimal)))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__2">MinBy(EnumValue, TValue)(Func(EnumValue, TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinBy__2_1">MinBy(EnumValue, TValue)(Func(EnumValue, TValue), IComparer(TValue))</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1">MinByOrDefault(EnumValue)(Func(EnumValue, Byte), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_6">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Byte)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_17">MinByOrDefault(EnumValue)(Func(EnumValue, SByte), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_12">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(SByte)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_3">MinByOrDefault(EnumValue)(Func(EnumValue, Int16), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_9">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int16)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_19">MinByOrDefault(EnumValue)(Func(EnumValue, UInt16), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_14">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt16)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_4">MinByOrDefault(EnumValue)(Func(EnumValue, Int32), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_10">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int32)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_20">MinByOrDefault(EnumValue)(Func(EnumValue, UInt32), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_15">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt32)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_5">MinByOrDefault(EnumValue)(Func(EnumValue, Int64), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_11">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Int64)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_21">MinByOrDefault(EnumValue)(Func(EnumValue, UInt64), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_16">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(UInt64)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_18">MinByOrDefault(EnumValue)(Func(EnumValue, Single), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_13">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Single)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_2">MinByOrDefault(EnumValue)(Func(EnumValue, Double), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_8">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Double)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_1">MinByOrDefault(EnumValue)(Func(EnumValue, Decimal), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__1_7">MinByOrDefault(EnumValue)(Func(EnumValue, Nullable(Decimal)), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__2_1">MinByOrDefault(EnumValue, TValue)(Func(EnumValue, TValue), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinByOrDefault__2">MinByOrDefault(EnumValue, TValue)(Func(EnumValue, TValue), IComparer(TValue), EnumValue)</a></td><td>Overloaded.  
Invokes a *selector* on each element of a *source* and returns the item with minimum value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__1">MinOrDefault(EnumValue)()</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__1_3">MinOrDefault(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__1_1">MinOrDefault(EnumValue)(IComparer(EnumValue))</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__1_2">MinOrDefault(EnumValue)(IComparer(EnumValue), EnumValue)</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__2">MinOrDefault(EnumValue, T)(Func(EnumValue, T))</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__2_3">MinOrDefault(EnumValue, T)(Func(EnumValue, T), T)</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__2_1">MinOrDefault(EnumValue, T)(Func(EnumValue, T), IComparer(T))</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_MinOrDefault__2_2">MinOrDefault(EnumValue, T)(Func(EnumValue, T), IComparer(T), T)</a></td><td>Overloaded.  
Returns minimum item from the sequence or default value.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_OrderBy__1">OrderBy(EnumValue)</a></td><td>
Sorts the elements of a sequence in ascending order.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_OrderByDescending__1">OrderByDescending(EnumValue)</a></td><td>
Sorts the elements of a sequence in descending order.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Page__1">Page(EnumValue)</a></td><td>
Extracts *pageSize* elements from a sequence at a particular one-based page number.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Prepend__1">Prepend(EnumValue)(EnumValue)</a></td><td>Overloaded.  
Prepends specified *element* to the collection start.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Prepend__1_1">Prepend(EnumValue)(EnumValue[])</a></td><td>Overloaded.  
Prepends specified *elements* to the collection start.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1">RunInParallel(EnumValue)(Action(EnumValue), String)</a></td><td>Overloaded.  
Runs in parallel actions for provided data source.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__1_1">RunInParallel(EnumValue)(Int32, Action(EnumValue), String)</a></td><td>Overloaded.  
Runs in parallel actions for provided data source.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2">RunInParallel(EnumValue, TTarget)(Func(EnumValue, TTarget), Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_2">RunInParallel(EnumValue, TTarget)(Int32, Func(EnumValue, TTarget), Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_1">RunInParallel(EnumValue, TTarget)(Func(EnumValue, TTarget), Int32, Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Threading_ParallelExtensions_RunInParallel__2_3">RunInParallel(EnumValue, TTarget)(Int32, Func(EnumValue, TTarget), Int32, Action(TTarget), String)</a></td><td>Overloaded.  
Implements Provider-Consumer pattern.
 (Defined by <a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_SkipLast__1">SkipLast(EnumValue)</a></td><td>
Skips a specified number of contiguous elements from the end of a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Slice__1">Slice(EnumValue)</a></td><td>
Extracts *count* elements from a sequence at a particular zero-based starting index.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Split__1">Split(EnumValue)</a></td><td>
Splits the input sequence into a sequence of chunks of the specified size.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TakeLast__1">TakeLast(EnumValue)</a></td><td>
Returns a specified number of contiguous elements from the end of a sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__3">ToCompositeRange(EnumValue, T, TKey)</a></td><td>
Converts sequence of elements to the composite range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeFrom__2">ToCompositeRangeFrom(EnumValue, T)(Func(EnumValue, T))</a></td><td>Overloaded.  
Converts sequence of elements to the composite range using only From boundary. The To boundary value is taken from the next item in sequence (+∞ for the last item in sequence)
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeFrom__3">ToCompositeRangeFrom(EnumValue, T, TKey)(Func(EnumValue, T), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Converts sequence of elements to the composite range using only From boundary. The To boundary value is taken from the next item in sequence (+∞ for the last item in sequence)
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeTo__2">ToCompositeRangeTo(EnumValue, T)(Func(EnumValue, T))</a></td><td>Overloaded.  
Converts sequence of elements to the composite range using only To boundary. The From boundary value is taken from the previous item in sequence (-∞ for the last item in sequence).
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeTo__3">ToCompositeRangeTo(EnumValue, T, TKey)(Func(EnumValue, T), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Converts sequence of elements to the composite range using only To boundary. The From boundary value is taken from the previous item in sequence (-∞ for the last item in sequence).
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToDictionary__2">ToDictionary(EnumValue, TKey)(Func(EnumValue, TKey), DictionaryDuplicate)</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> according to a specified key selector function and a duplicate handling policy.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToDictionary__2_1">ToDictionary(EnumValue, TKey)(Func(EnumValue, TKey), IEqualityComparer(TKey), DictionaryDuplicate)</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> according to a specified key selector function, a comparer and a duplicate handling policy.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToDictionary__3">ToDictionary(EnumValue, TKey, TElement)(Func(EnumValue, TKey), Func(EnumValue, TElement), DictionaryDuplicate)</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> according to a specified key selector function, an element selector function and a duplicate handling policy.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToDictionary__3_1">ToDictionary(EnumValue, TKey, TElement)(Func(EnumValue, TKey), Func(EnumValue, TElement), IEqualityComparer(TKey), DictionaryDuplicate)</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> according to a specified key selector function, an element selector function, a comparer and a duplicate handling policy.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1">ToHashSet(EnumValue)()</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__1_1">ToHashSet(EnumValue)(IEqualityComparer(EnumValue))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__2">ToHashSet(EnumValue, TKey)(Func(EnumValue, TKey))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a>.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToHashSet__2_1">ToHashSet(EnumValue, TKey)(Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1_2">TopoSort(EnumValue)(Func(EnumValue, IEnumerable(EnumValue)))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__1_3">TopoSort(EnumValue)(Func(EnumValue, IEnumerable(EnumValue)), IEqualityComparer(EnumValue))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2_2">TopoSort(EnumValue, TKey)(Func(EnumValue, IEnumerable(EnumValue)), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_TopoSort__2_3">TopoSort(EnumValue, TKey)(Func(EnumValue, IEnumerable(EnumValue)), Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Performs topological sort on *source*.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_ToStrings__1">ToStrings(EnumValue)</a></td><td>
Returns string representations of *source* items.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_Union__1">Union(EnumValue)</a></td><td>
Produces the set union of two sequences by using the default equality comparer.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2">UnionBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_UnionBy__2_1">UnionBy(EnumValue, TKey)(IEnumerable(EnumValue), Func(EnumValue, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Produces the set union of two sequences by using the specified key and <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Collections_EnumerableExtensions_WithIndex__1">WithIndex(EnumValue)</a></td><td>
Associates an index to each element of the source sequence.
 (Defined by <a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions</a>.)</td></tr></table>&nbsp;
<a href="#enumvalues-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />