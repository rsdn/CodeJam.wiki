# ValueOneOf(*T1*, *T2*, *T3*, *T4*) Structure
 

Value type tagged union for 4 types.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public struct ValueOneOf<T1, T2, T3, T4> : IOneOf<T1, T2, T3, T4>, 
	IEquatable<ValueOneOf<T1, T2, T3, T4>>

```

**VB**<br />
``` VB
Public Structure ValueOneOf(Of T1, T2, T3, T4)
	Implements IOneOf(Of T1, T2, T3, T4), IEquatable(Of ValueOneOf(Of T1, T2, T3, T4))
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ValueOneOf<'T1, 'T2, 'T3, 'T4> =  
    struct
        interface IOneOf<'T1, 'T2, 'T3, 'T4>
        interface IEquatable<ValueOneOf<'T1, 'T2, 'T3, 'T4>>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>Type of case 1</dd><dt>T2</dt><dd>Type of case 2</dd><dt>T3</dt><dd>Type of case 3</dd><dt>T4</dt><dd>Type of case 4</dd></dl>&nbsp;
The ValueOneOf(T1, T2, T3, T4) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_ValueOneOf_4_IsCase1">IsCase1</a></td><td>
Returns `true` if class contains value of type *T1*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_ValueOneOf_4_IsCase2">IsCase2</a></td><td>
Returns `true` if class contains value of type *T2*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_ValueOneOf_4_IsCase3">IsCase3</a></td><td>
Returns `true` if class contains value of type *T3*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_ValueOneOf_4_IsCase4">IsCase4</a></td><td>
Returns `true` if class contains value of type *T4*.</td></tr></table>&nbsp;
<a href="#valueoneof(*t1*,-*t2*,-*t3*,-*t4*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_Create">Create(T1)</a></td><td>
Creates instance of <a href="T_CodeJam_OneOf_4">OneOf(T1, T2, T3, T4)</a> for value of type *T1*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_Create_1">Create(T2)</a></td><td>
Creates instance of <a href="T_CodeJam_OneOf_4">OneOf(T1, T2, T3, T4)</a> for value of type *T2*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_Create_2">Create(T3)</a></td><td>
Creates instance of <a href="T_CodeJam_OneOf_4">OneOf(T1, T2, T3, T4)</a> for value of type *T3*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_Create_3">Create(T4)</a></td><td>
Creates instance of <a href="T_CodeJam_OneOf_4">OneOf(T1, T2, T3, T4)</a> for value of type *T4*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOneOf_4_Do">Do</a></td><td>
Calls action for actual type argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOneOf_4_Equals_1">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOneOf_4_Equals">Equals(ValueOneOf(T1, T2, T3, T4))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOneOf_4_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_ValueOneOf_4_GetValue__1">GetValue(TResult)</a></td><td>
Calls func for actual type argument and returns calculated value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#valueoneof(*t1*,-*t2*,-*t3*,-*t4*)-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Equality">Equality</a></td><td>
Equality operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Implicit">Implicit(T1 to ValueOneOf(T1, T2, T3, T4))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Implicit_1">Implicit(T2 to ValueOneOf(T1, T2, T3, T4))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Implicit_2">Implicit(T3 to ValueOneOf(T1, T2, T3, T4))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Implicit_3">Implicit(T4 to ValueOneOf(T1, T2, T3, T4))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOneOf_4_op_Inequality">Inequality</a></td><td>
Unequality operator.</td></tr></table>&nbsp;
<a href="#valueoneof(*t1*,-*t2*,-*t3*,-*t4*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />