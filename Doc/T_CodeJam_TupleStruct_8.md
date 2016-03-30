# TupleStruct(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *T8*) Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a 8-tuple.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
[PublicAPIAttribute]
public struct TupleStruct<T1, T2, T3, T4, T5, T6, T7, T8> : IStructuralEquatable, 
	IStructuralComparable, IComparable

```

**VB**<br />
``` VB
<SerializableAttribute>
<PublicAPIAttribute>
Public Structure TupleStruct(Of T1, T2, T3, T4, T5, T6, T7, T8)
	Implements IStructuralEquatable, IStructuralComparable, IComparable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
[<PublicAPIAttribute>]
type TupleStruct<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7, 'T8> =  
    struct
        interface IStructuralEquatable
        interface IStructuralComparable
        interface IComparable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of the component 1 of the tuple.</dd><dt>T2</dt><dd>The type of the component 2 of the tuple.</dd><dt>T3</dt><dd>The type of the component 3 of the tuple.</dd><dt>T4</dt><dd>The type of the component 4 of the tuple.</dd><dt>T5</dt><dd>The type of the component 5 of the tuple.</dd><dt>T6</dt><dd>The type of the component 6 of the tuple.</dd><dt>T7</dt><dd>The type of the component 7 of the tuple.</dd><dt>T8</dt><dd>The type of the component 8 of the tuple.</dd></dl>&nbsp;
The TupleStruct(T1, T2, T3, T4, T5, T6, T7, T8) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_8__ctor">TupleStruct(T1, T2, T3, T4, T5, T6, T7, T8)</a></td><td>
Initialize instance.</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*,-*t8*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item1">Item1</a></td><td>
The value of the component 1 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item2">Item2</a></td><td>
The value of the component 2 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item3">Item3</a></td><td>
The value of the component 3 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item4">Item4</a></td><td>
The value of the component 4 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item5">Item5</a></td><td>
The value of the component 5 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item6">Item6</a></td><td>
The value of the component 6 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item7">Item7</a></td><td>
The value of the component 7 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_8_Item8">Item8</a></td><td>
The value of the component 8 of the tuple.</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*,-*t8*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_8_Equals">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_8_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_8_ToString">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*,-*t4*,-*t5*,-*t6*,-*t7*,-*t8*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />