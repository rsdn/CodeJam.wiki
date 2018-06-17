# RangeBoundaryFrom(*T*) Structure
 

The From boundary of the range.

The From boundary of the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct RangeBoundaryFrom<T> : IEquatable<RangeBoundaryFrom<T>>, 
	IComparable<RangeBoundaryFrom<T>>, IComparable<RangeBoundaryTo<T>>, IComparable<T>, 
	IComparable, IFormattable

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure RangeBoundaryFrom(Of T)
	Implements IEquatable(Of RangeBoundaryFrom(Of T)), IComparable(Of RangeBoundaryFrom(Of T)), 
	IComparable(Of RangeBoundaryTo(Of T)), IComparable(Of T), IComparable, 
	IFormattable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type RangeBoundaryFrom<'T> =  
    struct
        interface IEquatable<RangeBoundaryFrom<'T>>
        interface IComparable<RangeBoundaryFrom<'T>>
        interface IComparable<RangeBoundaryTo<'T>>
        interface IComparable<'T>
        interface IComparable
        interface IFormattable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd></dl>&nbsp;
The RangeBoundaryFrom(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1__ctor">RangeBoundaryFrom(T)</a></td><td>
Creates a new range boundary.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a></td><td>
The boundary has a value (is not an infinite boundary).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_IsEmpty">IsEmpty</a></td><td>
The boundary == ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_IsExclusiveBoundary">IsExclusiveBoundary</a></td><td>
The boundary has value (is not an infinite boundary) but does not include the value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_IsInclusiveBoundary">IsInclusiveBoundary</a></td><td>
The boundary has value (is not an infinite boundary) and does include the value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_IsNegativeInfinity">IsNegativeInfinity</a></td><td>
The boundary == -∞.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_IsNotEmpty">IsNotEmpty</a></td><td>
The boundary != ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_Kind">Kind</a></td><td>
The kind of the boundary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_Value">Value</a></td><td>
The value of the boundary.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_AdjustAndCreate">AdjustAndCreate</a></td><td>
Infrastructure helper method to create a boundary that handles default and infinite values. The boundaryKind should be either Inclusive or Exclusive</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo_2">CompareTo(T)</a></td><td>
Compares the current boundary with the value of another From boundary. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo">CompareTo(RangeBoundaryFrom(T))</a></td><td>
Compares the current boundary with another one. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo_1">CompareTo(RangeBoundaryTo(T))</a></td><td>
Compares the current boundary with another one. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current boundary and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_Equals">Equals(RangeBoundaryFrom(T))</a></td><td>
Indicates whether the current boundary is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetComplementation">GetComplementation</a></td><td>
Returns complementation for the boundary. The conversions are: * 'a]' -> '(a' * '[a' -> 'a)' * 'a)' -> '[a' * '(a' -> 'a]' Empty or infinite boundaries will throw. Check the <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> before calling the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current boundary.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetValueOrDefault">GetValueOrDefault()</a></td><td>
The value of the boundary or the default(T) if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> property equals to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetValueOrDefault_1">GetValueOrDefault(T)</a></td><td>
The value of the boundary or the *defaultValue* if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> property equals to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_IsComplementationFor">IsComplementationFor</a></td><td>
Checks that the boundary is complementation for specified boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_IsValid">IsValid</a></td><td>
Infrastructure helper method to check if the value can be used as the value of the boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToExclusive">ToExclusive</a></td><td>
Creates a new boundary with exclusive boundary kind if the current boundary has a value. The original boundary is returned otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToInclusive">ToInclusive</a></td><td>
Creates a new boundary with inclusive boundary kind if the current boundary has a value. The original boundary is returned otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString">ToString()</a></td><td>
Returns string representation of the boundary.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString_1">ToString(String)</a></td><td>
Returns string representation of the boundary using the specified format string. If *T* does not implement  the format string is ignored</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString_2">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the boundary using the specified format string. If *T* does not implement  the format string is ignored</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue">WithValue(Func(T, T))</a></td><td>
Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue__1">WithValue(T2)(Func(T, T2))</a></td><td>
Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThan_3">GreaterThan(T, RangeBoundaryFrom(T))</a></td><td>
Implements the operator >.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThan">GreaterThan(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Implements the operator >.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThan_1">GreaterThan(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Implements the operator >.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThan_2">GreaterThan(RangeBoundaryFrom(T), T)</a></td><td>
Implements the operator >.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThanOrEqual_3">GreaterThanOrEqual(T, RangeBoundaryFrom(T))</a></td><td>
Implements the operator >=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThanOrEqual">GreaterThanOrEqual(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Implements the operator >=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThanOrEqual_1">GreaterThanOrEqual(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Implements the operator >=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_GreaterThanOrEqual_2">GreaterThanOrEqual(RangeBoundaryFrom(T), T)</a></td><td>
Implements the operator >=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThan_3">LessThan(T, RangeBoundaryFrom(T))</a></td><td>
Implements the operator <.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThan">LessThan(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Implements the operator <.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThan_1">LessThan(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Implements the operator <.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThan_2">LessThan(RangeBoundaryFrom(T), T)</a></td><td>
Implements the operator <.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThanOrEqual_3">LessThanOrEqual(T, RangeBoundaryFrom(T))</a></td><td>
Implements the operator <=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThanOrEqual">LessThanOrEqual(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Implements the operator <=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThanOrEqual_1">LessThanOrEqual(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Implements the operator <=.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_op_LessThanOrEqual_2">LessThanOrEqual(RangeBoundaryFrom(T), T)</a></td><td>
Implements the operator <=.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_RangeBoundaryFrom_1_Empty">Empty</a></td><td>
Empty range boundary, ∅.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_RangeBoundaryFrom_1_NegativeInfinity">NegativeInfinity</a></td><td>
Negative infinity, -∞.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-structure">Back to Top</a>

## Remarks
Heavy tuned to be as fast as it is possible. The order of borders is the following: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />