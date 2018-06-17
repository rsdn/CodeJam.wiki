# Range(*T*, *TKey*) Structure
 

Describes a range of the values with a key attached.

Describes a range of the values.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Range<T, TKey> : IEquatable<Range<T, TKey>>, 
	IFormattable

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Range(Of T, TKey)
	Implements IEquatable(Of Range(Of T, TKey)), 
	IFormattable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type Range<'T, 'TKey> =  
    struct
        interface IEquatable<Range<'T, 'TKey>>
        interface IFormattable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>&nbsp;
The Range(T, TKey) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2__ctor_1">Range(T, TKey)(T, T, TKey)</a></td><td>
Creates instance of</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2__ctor">Range(T, TKey)(RangeBoundaryFrom(T), RangeBoundaryTo(T), TKey)</a></td><td>
Creates instance of</td></tr></table>&nbsp;
<a href="#range(*t*,-*tkey*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_From">From</a></td><td>
Boundary From. Limits the values from the left.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_FromValue">FromValue</a></td><td>
The value of Boundary From.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_IsEmpty">IsEmpty</a></td><td>
The range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_IsInfinite">IsInfinite</a></td><td>
The range is Infinite range (-∞..+∞).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_IsNotEmpty">IsNotEmpty</a></td><td>
The range is NOT empty, ≠ ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_IsSinglePoint">IsSinglePoint</a></td><td>
The range is Zero length range (the values of the boundary From and the boundary To are the same).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_Key">Key</a></td><td>
The value associated with the range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_To">To</a></td><td>
Boundary To. Limits the values from the right.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_Range_2_ToValue">ToValue</a></td><td>
The value of Boundary To.</td></tr></table>&nbsp;
<a href="#range(*t*,-*tkey*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Clamp">Clamp</a></td><td>
Ensures that the value fits into a range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains_3">Contains(T)</a></td><td>
Determines whether the range contains the specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains">Contains(Range(T))</a></td><td>
Determines whether the range contains another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains_1">Contains(RangeBoundaryFrom(T))</a></td><td>
Determines whether the range contains the specified range boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains_2">Contains(RangeBoundaryTo(T))</a></td><td>
Determines whether the range contains the specified range boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains_4">Contains(T, T)</a></td><td>
Determines whether the range contains another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Contains__1">Contains(TKey2)(Range(T, TKey2))</a></td><td>
Determines whether the range contains another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_EndsBefore_3">EndsBefore(T)</a></td><td>
Determines whether the range ends before the value specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_EndsBefore">EndsBefore(Range(T))</a></td><td>
Determines whether the range ends before the range specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_EndsBefore_1">EndsBefore(RangeBoundaryFrom(T))</a></td><td>
Determines whether the range ends before the boundary specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_EndsBefore_2">EndsBefore(RangeBoundaryTo(T))</a></td><td>
Determines whether the range ends before the boundary specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_EndsBefore__1">EndsBefore(TKey2)(Range(T, TKey2))</a></td><td>
Determines whether the range ends before the range specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current range and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Equals">Equals(Range(T, TKey))</a></td><td>
Indicates whether the current range is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ExtendFrom_1">ExtendFrom(T)</a></td><td>
Extends the range from the left.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ExtendFrom">ExtendFrom(RangeBoundaryFrom(T))</a></td><td>
Extends the range from the left.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ExtendTo_1">ExtendTo(T)</a></td><td>
Extends the range from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ExtendTo">ExtendTo(RangeBoundaryTo(T))</a></td><td>
Extends the range from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for the current range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_HasIntersection">HasIntersection(Range(T))</a></td><td>
Determines whether the range has intersection with another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_HasIntersection_1">HasIntersection(T, T)</a></td><td>
Determines whether the range has intersection with another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_HasIntersection__1">HasIntersection(TKey2)(Range(T, TKey2))</a></td><td>
Determines whether the range has intersection with another range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Intersect">Intersect(Range(T))</a></td><td>
Returns an intersection of the the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Intersect_1">Intersect(T, T)</a></td><td>
Returns an intersection of the the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Intersect__1">Intersect(TKey2)(Range(T, TKey2))</a></td><td>
Returns an intersection of the the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_MakeExclusive">MakeExclusive</a></td><td>
Replaces inclusive boundaries with exclusive ones with the values from the selector callbacks</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_MakeInclusive">MakeInclusive</a></td><td>
Replaces exclusive boundaries with inclusive ones with the values from the selector callbacks</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_StartsAfter_3">StartsAfter(T)</a></td><td>
Determines whether the range starts after the value specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_StartsAfter">StartsAfter(Range(T))</a></td><td>
Determines whether the range starts after the range specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_StartsAfter_1">StartsAfter(RangeBoundaryFrom(T))</a></td><td>
Determines whether the range starts after the boundary specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_StartsAfter_2">StartsAfter(RangeBoundaryTo(T))</a></td><td>
Determines whether the range starts after the boundary specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_StartsAfter__1">StartsAfter(TKey2)(Range(T, TKey2))</a></td><td>
Determines whether the range starts after the range specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ToString">ToString()</a></td><td>
Returns string representation of the range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ToString_2">ToString(String)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_TrimFrom_1">TrimFrom(T)</a></td><td>
Trims the range from the left.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_TrimFrom">TrimFrom(RangeBoundaryFrom(T))</a></td><td>
Trims the range from the left.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_TrimTo_1">TrimTo(T)</a></td><td>
Trims the range from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_TrimTo">TrimTo(RangeBoundaryTo(T))</a></td><td>
Trims the range from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Union_1">Union(T)</a></td><td>
Returns a union range containing original range and the *value*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Union">Union(Range(T))</a></td><td>
Returns a union range containing both of the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Union_2">Union(T, T)</a></td><td>
Returns a union range containing both of the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_Union__1">Union(TKey2)(Range(T, TKey2))</a></td><td>
Returns a union range containing both of the ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_WithKey__1">WithKey(TKey2)</a></td><td>
Creates a new range with the key specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_WithoutKey">WithoutKey</a></td><td>
Creates a range without a range key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_WithValues__1">WithValues(T2)(Func(T, T2))</a></td><td>
Updates the values of the boundaries of the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_Range_2_WithValues__1_1">WithValues(T2)(Func(T, T2), Func(T, T2))</a></td><td>
Updates the values of the boundaries of the range.</td></tr></table>&nbsp;
<a href="#range(*t*,-*tkey*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_2_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_2_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#range(*t*,-*tkey*)-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_Range_2_Empty">Empty</a></td><td>
Empty range, ∅</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_Range_2_Infinite">Infinite</a></td><td>
Infinite range, (-∞..+∞)</td></tr></table>&nbsp;
<a href="#range(*t*,-*tkey*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />