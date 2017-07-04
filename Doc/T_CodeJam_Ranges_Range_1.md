# Range(*T*) Structure
 

Describes a range of the values.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Range<T> : IRangeFactory<T, Range<T>>, 
	IRange<T>, IEquatable<Range<T>>, IFormattable

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Range(Of T)
	Implements IRangeFactory(Of T, Range(Of T)), 
	IRange(Of T), IEquatable(Of Range(Of T)), IFormattable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type Range<'T> =  
    struct
        interface IRangeFactory<'T, Range<'T>>
        interface IRange<'T>
        interface IEquatable<Range<'T>>
        interface IFormattable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd></dl>&nbsp;
The Range(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1__ctor_1">Range(T)(T, T)</a></td><td>
Creates instance of</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1__ctor">Range(T)(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Creates instance of</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_From">From</a></td><td>
Boundary From. Limits the values from the left.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_FromValue">FromValue</a></td><td>
The value of Boundary From.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_IsEmpty">IsEmpty</a></td><td>
The range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_IsInfinite">IsInfinite</a></td><td>
The range is Infinite range (-∞..+∞).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_IsNotEmpty">IsNotEmpty</a></td><td>
The range is NOT empty, ≠ ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_IsSinglePoint">IsSinglePoint</a></td><td>
The range is Zero length range (the values of the boundary From and the boundary To are the same).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_To">To</a></td><td>
Boundary To. Limits the values from the right.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_1_ToValue">ToValue</a></td><td>
The value of Boundary To.</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current range and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_Equals">Equals(Range(T))</a></td><td>
Indicates whether the current range is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for the current range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_ToString">ToString()</a></td><td>
Returns string representation of the range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_ToString_2">ToString(String)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_1_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_1_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_1_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_Range_1_Empty">Empty</a></td><td>
Empty range, ∅</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_Range_1_Infinite">Infinite</a></td><td>
Infinite range, (-∞..+∞)</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Clamp__1">Clamp(T)</a></td><td>
Ensures that the value fits into a range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Contains__1_2">Contains(T)(T)</a></td><td>Overloaded.  
Determines whether the range contains the specified value.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Contains__1">Contains(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Determines whether the range contains the specified range boundary.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Contains__1_1">Contains(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Determines whether the range contains the specified range boundary.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Contains__1_3">Contains(T)(T, T)</a></td><td>Overloaded.  
Determines whether the range contains another range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_EndsBefore__1_2">EndsBefore(T)(T)</a></td><td>Overloaded.  
Determines whether the range ends before the value specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_EndsBefore__1">EndsBefore(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Determines whether the range ends before the boundary specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_EndsBefore__1_1">EndsBefore(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Determines whether the range ends before the boundary specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_ExtendFrom__1_1">ExtendFrom(T)(T)</a></td><td>Overloaded.  
Extends the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_ExtendFrom__1">ExtendFrom(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Extends the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_ExtendTo__1_1">ExtendTo(T)(T)</a></td><td>Overloaded.  
Extends the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_ExtendTo__1">ExtendTo(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Extends the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetComplementation__1_1">GetComplementation(T)</a></td><td>
Returns complementation composite range. Result range contains result of (infinityRange.Exclude(*range*).
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_HasIntersection__1">HasIntersection(T)(T, T)</a></td><td>Overloaded.  
Determines whether the range has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_HasIntersection__2">HasIntersection(T, TRange)(TRange)</a></td><td>Overloaded.  
Determines whether the range has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Intersect__1">Intersect(T)(T, T)</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Intersect__2">Intersect(T, TRange)(TRange)</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_MakeExclusive__1">MakeExclusive(T)</a></td><td>
Replaces inclusive boundaries with exclusive ones with the values from the selector callbacks
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_MakeInclusive__1">MakeInclusive(T)</a></td><td>
Replaces exclusive boundaries with inclusive ones with the values from the selector callbacks
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_StartsAfter__1_2">StartsAfter(T)(T)</a></td><td>Overloaded.  
Determines whether the range starts after the value specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_StartsAfter__1">StartsAfter(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Determines whether the range starts after the boundary specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_StartsAfter__1_1">StartsAfter(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Determines whether the range starts after the boundary specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__1">ToCompositeRange(T)</a></td><td>
Converts range to the composite range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_TrimFrom__1_1">TrimFrom(T)(T)</a></td><td>Overloaded.  
Trims the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_TrimFrom__1">TrimFrom(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Trims the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_TrimTo__1_1">TrimTo(T)(T)</a></td><td>Overloaded.  
Trims the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_TrimTo__1">TrimTo(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Trims the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Union__1">Union(T)(T, T)</a></td><td>Overloaded.  
Returns a union range containing both of the ranges.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_Union__2">Union(T, TRange)(TRange)</a></td><td>Overloaded.  
Returns a union range containing both of the ranges.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_WithKey__2">WithKey(T, TKey2)</a></td><td>
Creates a new range with the key specified.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_WithValues__2">WithValues(T, T2)(Func(T, T2))</a></td><td>Overloaded.  
Updates the values of the boundaries of the range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_RangeExtensions_WithValues__2_1">WithValues(T, T2)(Func(T, T2), Func(T, T2))</a></td><td>Overloaded.  
Updates the values of the boundaries of the range.
 (Defined by <a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#range(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />