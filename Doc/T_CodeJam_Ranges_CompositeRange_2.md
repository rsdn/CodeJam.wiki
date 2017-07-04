# CompositeRange(*T*, *TKey*) Structure
 

Describes a range of the values.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct CompositeRange<T, TKey> : IEquatable<CompositeRange<T, TKey>>, 
	IFormattable, ICompositeRange<T>

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure CompositeRange(Of T, TKey)
	Implements IEquatable(Of CompositeRange(Of T, TKey)), 
	IFormattable, ICompositeRange(Of T)
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type CompositeRange<'T, 'TKey> =  
    struct
        interface IEquatable<CompositeRange<'T, 'TKey>>
        interface IFormattable
        interface ICompositeRange<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Should implement  or .</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>&nbsp;
The CompositeRange(T, TKey) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2__ctor">CompositeRange(T, TKey)(Range(T, TKey))</a></td><td>
Creates instance of .</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2__ctor_1">CompositeRange(T, TKey)(IEnumerable(Range(T, TKey)))</a></td><td>
Creates instance of .</td></tr></table>&nbsp;
<a href="#compositerange(*t*,-*tkey*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_2_ContainingRange">ContainingRange</a></td><td>
Range that contains all subranges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_2_IsEmpty">IsEmpty</a></td><td>
The composite range is empty, ∅.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_2_IsMerged">IsMerged</a></td><td>
The composite range cannot be simplified anymore. Subranges do not intersect and start one exactly after another.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_2_IsNotEmpty">IsNotEmpty</a></td><td>
The composite range is NOT empty, ≠ ∅</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_CompositeRange_2_SubRanges">SubRanges</a></td><td>
Collection of subranges.</td></tr></table>&nbsp;
<a href="#compositerange(*t*,-*tkey*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current range and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_Equals">Equals(CompositeRange(T, TKey))</a></td><td>
Indicates whether the current range is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_GetHashCode">GetHashCode</a></td><td>
Returns a hash code for the current range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_Merge">Merge</a></td><td>
Returns simplified composite range. Adjacent ranges with same keys will be merged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_ToString">ToString()</a></td><td>
Returns string representation of the range.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_ToString_2">ToString(String)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr></table>&nbsp;
<a href="#compositerange(*t*,-*tkey*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_op_Equality">Equality</a></td><td>
Implements the operator ==.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRange_2_op_Inequality">Inequality</a></td><td>
Implements the operator !=.</td></tr></table>&nbsp;
<a href="#compositerange(*t*,-*tkey*)-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_CompositeRange_2_Empty">Empty</a></td><td>
Empty range, ∅</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Ranges_CompositeRange_2_Infinite">Infinite</a></td><td>
Infinite range, (-∞..+∞)</td></tr></table>&nbsp;
<a href="#compositerange(*t*,-*tkey*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">System.IComparable(T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">System.IComparable</a><br />