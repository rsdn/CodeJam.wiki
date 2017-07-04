# OneOf(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*) Class
 

Tagged union for 7 types.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.OneOf(T1, T2, T3, T4, T5, T6, T7)<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class OneOf<T1, T2, T3, T4, T5, T6, T7> : IOneOf<T1, T2, T3, T4, T5, T6, T7>, 
	IEquatable<OneOf<T1, T2, T3, T4, T5, T6, T7>>

```

**VB**<br />
``` VB
Public MustInherit Class OneOf(Of T1, T2, T3, T4, T5, T6, T7)
	Implements IOneOf(Of T1, T2, T3, T4, T5, T6, T7), 
	IEquatable(Of OneOf(Of T1, T2, T3, T4, T5, T6, T7))
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type OneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7> =  
    class
        interface IOneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7>
        interface IEquatable<OneOf<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7>>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>Type of case 1</dd><dt>T2</dt><dd>Type of case 2</dd><dt>T3</dt><dd>Type of case 3</dd><dt>T4</dt><dd>Type of case 4</dd><dt>T5</dt><dd>Type of case 5</dd><dt>T6</dt><dd>Type of case 6</dd><dt>T7</dt><dd>Type of case 7</dd></dl>&nbsp;
The OneOf(T1, T2, T3, T4, T5, T6, T7) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_OneOf_7__ctor">OneOf(T1, T2, T3, T4, T5, T6, T7)</a></td><td>
Initializes a new instance of the OneOf(T1, T2, T3, T4, T5, T6, T7) class</td></tr></table>&nbsp;
<a href="#oneof(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase1">IsCase1</a></td><td>
Returns `true` if class contains value of type *T1*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase2">IsCase2</a></td><td>
Returns `true` if class contains value of type *T2*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase3">IsCase3</a></td><td>
Returns `true` if class contains value of type *T3*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase4">IsCase4</a></td><td>
Returns `true` if class contains value of type *T4*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase5">IsCase5</a></td><td>
Returns `true` if class contains value of type *T5*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase6">IsCase6</a></td><td>
Returns `true` if class contains value of type *T6*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_OneOf_7_IsCase7">IsCase7</a></td><td>
Returns `true` if class contains value of type *T7*.</td></tr></table>&nbsp;
<a href="#oneof(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create">Create(T1)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T1*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_1">Create(T2)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T2*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_2">Create(T3)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T3*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_3">Create(T4)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T4*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_4">Create(T5)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T5*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_5">Create(T6)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T6*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_Create_6">Create(T7)</a></td><td>
Creates instance of OneOf(T1, T2, T3, T4, T5, T6, T7) for value of type *T7*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_OneOf_7_Do">Do</a></td><td>
Calls action for actual type argument.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_OneOf_7_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified object is equal to the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_OneOf_7_Equals">Equals(OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_OneOf_7_GetHashCode">GetHashCode</a></td><td>
Serves as the default hash function.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_OneOf_7_GetValue__1">GetValue(TResult)</a></td><td>
Calls func for actual type argument and returns calculated value.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#oneof(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*)-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Equality">Equality</a></td><td>
Equality operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit">Implicit(T1 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_1">Implicit(T2 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_2">Implicit(T3 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_3">Implicit(T4 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_4">Implicit(T5 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_5">Implicit(T6 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Implicit_6">Implicit(T7 to OneOf(T1, T2, T3, T4, T5, T6, T7))</a></td><td>
Implicit cast operator.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OneOf_7_op_Inequality">Inequality</a></td><td>
Unequality operator.</td></tr></table>&nbsp;
<a href="#oneof(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />