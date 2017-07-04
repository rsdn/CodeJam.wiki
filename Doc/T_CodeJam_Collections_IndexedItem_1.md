# IndexedItem(*T*) Structure
 

Represents an element associated with its index in a sequence.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public struct IndexedItem<T> : IEquatable<IndexedItem<T>>

```

**VB**<br />
``` VB
Public Structure IndexedItem(Of T)
	Implements IEquatable(Of IndexedItem(Of T))
```

**F#**<br />
``` F#
[<SealedAttribute>]
type IndexedItem<'T> =  
    struct
        interface IEquatable<IndexedItem<'T>>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:CodeJam.Collections.IndexedItem`1"\]</dd></dl>&nbsp;
The IndexedItem(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_IndexedItem_1__ctor">IndexedItem(T)</a></td><td>
Initializes a new instance of the IndexedItem(T).</td></tr></table>&nbsp;
<a href="#indexeditem(*t*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_IndexedItem_1_Index">Index</a></td><td>
Gets the index of the element in a sequence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_IndexedItem_1_IsFirst">IsFirst</a></td><td>
Determines if the value is first in a sequence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_IndexedItem_1_IsLast">IsLast</a></td><td>
Determines if the value is last in a sequence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_Collections_IndexedItem_1_Item">Item</a></td><td>
Gets the value of the element.</td></tr></table>&nbsp;
<a href="#indexeditem(*t*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_IndexedItem_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_IndexedItem_1_Equals">Equals(IndexedItem(T))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_IndexedItem_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#indexeditem(*t*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_IndexedItem_1_op_Equality">Equality</a></td><td>
Operator ==</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_IndexedItem_1_op_Inequality">Inequality</a></td><td>
Operator !=</td></tr></table>&nbsp;
<a href="#indexeditem(*t*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />