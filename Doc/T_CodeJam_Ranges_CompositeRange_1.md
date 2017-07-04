# CompositeRange(*T*) Structure
 

Describes a composite range that contains some subranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct CompositeRange<T> : IEquatable<CompositeRange<T>>, 
	IFormattable, ICompositeRange<T>

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure CompositeRange(Of T)
	Implements IEquatable(Of CompositeRange(Of T)), IFormattable, 
	ICompositeRange(Of T)
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type CompositeRange<'T> =  
    struct
        interface IEquatable<CompositeRange<'T>>
        interface IFormattable
        interface ICompositeRange<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd></dl>&nbsp;
The CompositeRange(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1__ctor">CompositeRange(T)(Range(T))</a></td><td>
Creates instance of .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1__ctor_1">CompositeRange(T)(IEnumerable(Range(T)))</a></td><td>
Creates instance of .</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_1_ContainingRange">ContainingRange</a></td><td>
Range that contains all subranges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_1_IsEmpty">IsEmpty</a></td><td>
The composite range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_1_IsMerged">IsMerged</a></td><td>
The composite range cannot be simplified anymore. Subranges do not intersect and start one exactly after another.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_1_IsNotEmpty">IsNotEmpty</a></td><td>
The composite range is NOT empty, ≠ ∅</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_1_SubRanges">SubRanges</a></td><td>
Collection of subranges.</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current range and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_Equals">Equals(CompositeRange(T))</a></td><td>
Indicates whether the current range is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for the current range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_Merge">Merge</a></td><td>
Returns simplified composite range. Adjacent ranges with same keys will be merged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_ToString">ToString()</a></td><td>
Returns string representation of the range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_ToString_2">ToString(String)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRange_1_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_CompositeRange_1_Empty">Empty</a></td><td>
Empty range, ∅</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_CompositeRange_1_Infinite">Infinite</a></td><td>
Infinite range, (-∞..+∞)</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__1_3">Contains(T)(T)</a></td><td>Overloaded.  
Determines whether the composite range contains the specified value.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__1">Contains(T)(Range(T))</a></td><td>Overloaded.  
Determines whether the composite range contains another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__1_1">Contains(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Determines whether the composite range contains the specified range boundary.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__1_2">Contains(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Determines whether the composite range contains the specified range boundary.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__1_4">Contains(T)(T, T)</a></td><td>Overloaded.  
Determines whether the composite range contains another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__2_1">Contains(T, TCompositeRange)(TCompositeRange)</a></td><td>Overloaded.  
Determines whether the composite range contains another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Contains__2">Contains(T, TKey2)(Range(T, TKey2))</a></td><td>Overloaded.  
Determines whether the composite range contains another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Except__1">Except(T)(Range(T))</a></td><td>Overloaded.  
Returns source range with other range excluded.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Except__1_1">Except(T)(T, T)</a></td><td>Overloaded.  
Returns source range with other range excluded.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Except__2_1">Except(T, TCompositeRange)(TCompositeRange)</a></td><td>Overloaded.  
Returns source range with other range excluded.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Except__2">Except(T, TKey2)(Range(T, TKey2))</a></td><td>Overloaded.  
Returns source range with other range excluded.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ExtendFrom__1_1">ExtendFrom(T)(T)</a></td><td>Overloaded.  
Extends the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ExtendFrom__1">ExtendFrom(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Extends the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ExtendTo__1_1">ExtendTo(T)(T)</a></td><td>Overloaded.  
Extends the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ExtendTo__1">ExtendTo(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Extends the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetComplementation__1">GetComplementation(T)</a></td><td>
Returns complementation composite range. Result range contains result of (infinityRange.Exclude(*compositeRange*).
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection__1_1">GetIntersection(T)(T)</a></td><td>Overloaded.  
Returns ranges that has intersections with passed range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection__1">GetIntersection(T)(Range(T))</a></td><td>Overloaded.  
Returns ranges that has intersections with passed range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection__1_2">GetIntersection(T)(T, T)</a></td><td>Overloaded.  
Returns ranges that has intersections with passed range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection__2">GetIntersection(T, TKey2)(Range(T, TKey2))</a></td><td>Overloaded.  
Returns ranges that has intersections with passed range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetIntersections__1">GetIntersections(T)</a></td><td>
Returns all range intersections from the composite range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_HasIntersection__1">HasIntersection(T)(Range(T))</a></td><td>Overloaded.  
Determines whether the composite range has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_HasIntersection__1_1">HasIntersection(T)(T, T)</a></td><td>Overloaded.  
Determines whether the composite has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_HasIntersection__2_1">HasIntersection(T, TCompositeRange)(TCompositeRange)</a></td><td>Overloaded.  
Determines whether the composite range has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_HasIntersection__2">HasIntersection(T, TKey2)(Range(T, TKey2))</a></td><td>Overloaded.  
Determines whether the composite range has intersection with another range.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Intersect__1">Intersect(T)(Range(T))</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Intersect__1_1">Intersect(T)(T, T)</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Intersect__2_1">Intersect(T, TCompositeRange)(TCompositeRange)</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Intersect__2">Intersect(T, TKey2)(Range(T, TKey2))</a></td><td>Overloaded.  
Returns an intersection of the the ranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_MakeExclusive__1">MakeExclusive(T)</a></td><td>
Replaces inclusive boundaries with exclusive ones with the values from the selector callbacks
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_MakeInclusive__1">MakeInclusive(T)</a></td><td>
Replaces exclusive boundaries with inclusive ones with the values from the selector callbacks
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_TrimFrom__1_1">TrimFrom(T)(T)</a></td><td>Overloaded.  
Trims the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_TrimFrom__1">TrimFrom(T)(RangeBoundaryFrom(T))</a></td><td>Overloaded.  
Trims the range from the left.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_TrimTo__1_1">TrimTo(T)(T)</a></td><td>Overloaded.  
Trims the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_TrimTo__1">TrimTo(T)(RangeBoundaryTo(T))</a></td><td>Overloaded.  
Trims the range from the right.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Union__1">Union(T)(CompositeRange(T))</a></td><td>Overloaded.  
Returns a union range containing all subranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_Union__1_1">Union(T)(Range(T))</a></td><td>Overloaded.  
Returns a union range containing all subranges.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_WithKeys__2">WithKeys(T, TKey2)</a></td><td>
Creates a new composite range with the key specified.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_WithValues__2">WithValues(T, T2)(Func(T, T2))</a></td><td>Overloaded.  
Creates a new composite range with the key specified.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_WithValues__2_1">WithValues(T, T2)(Func(T, T2), Func(T, T2))</a></td><td>Overloaded.  
Creates a new composite range with the key specified.
 (Defined by <a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a>.)</td></tr></table>&nbsp;
<a href="#compositerange(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />