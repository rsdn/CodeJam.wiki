# TupleStruct(*T1*, *T2*, *T3*) Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a 3-tuple.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
[PublicAPIAttribute]
public struct TupleStruct<T1, T2, T3> : IStructuralEquatable, 
	IStructuralComparable, IComparable

```

**VB**<br />
``` VB
<SerializableAttribute>
<PublicAPIAttribute>
Public Structure TupleStruct(Of T1, T2, T3)
	Implements IStructuralEquatable, IStructuralComparable, IComparable
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
[<PublicAPIAttribute>]
type TupleStruct<'T1, 'T2, 'T3> =  
    struct
        interface IStructuralEquatable
        interface IStructuralComparable
        interface IComparable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of the component 1 of the tuple.</dd><dt>T2</dt><dd>The type of the component 2 of the tuple.</dd><dt>T3</dt><dd>The type of the component 3 of the tuple.</dd></dl>&nbsp;
The TupleStruct(T1, T2, T3) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_3__ctor">TupleStruct(T1, T2, T3)</a></td><td>
Initialize instance.</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_3_Item1">Item1</a></td><td>
The value of the component 1 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_3_Item2">Item2</a></td><td>
The value of the component 2 of the tuple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_TupleStruct_3_Item3">Item3</a></td><td>
The value of the component 3 of the tuple.</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_3_Equals">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_3_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_TupleStruct_3_ToString">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#tuplestruct(*t1*,-*t2*,-*t3*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />