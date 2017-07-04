# RangeIntersection(*T*, *TKey*) Structure
 

Describes an intersection of multiple ranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public struct RangeIntersection<T, TKey> : IFormattable

```

**VB**<br />
``` VB
Public Structure RangeIntersection(Of T, TKey)
	Implements IFormattable
```

**F#**<br />
``` F#
[<SealedAttribute>]
type RangeIntersection<'T, 'TKey> =  
    struct
        interface IFormattable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>&nbsp;
The RangeIntersection(T, TKey) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeIntersection_2_IntersectionRange">IntersectionRange</a></td><td>
The common part for all ranges in intersection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeIntersection_2_IsEmpty">IsEmpty</a></td><td>
Gets a value indicating whether the intersection does not contain any ranges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeIntersection_2_IsNotEmpty">IsNotEmpty</a></td><td>
Gets a value indicating whether the intersection contains any ranges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Ranges_RangeIntersection_2_Ranges">Ranges</a></td><td>
The ranges in the intersection, if any.</td></tr></table>&nbsp;
<a href="#rangeintersection(*t*,-*tkey*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeIntersection_2_ToString">ToString()</a></td><td>
Returns string representation of the range intersection.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeIntersection_2_ToString_1">ToString(IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeIntersection_2_ToString_2">ToString(String)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeIntersection_2_ToString_3">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the range using the specified format string. If *T* does not implement  the format string is ignored.</td></tr></table>&nbsp;
<a href="#rangeintersection(*t*,-*tkey*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">System.IFormattable</a><br />