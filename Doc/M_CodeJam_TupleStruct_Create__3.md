# TupleStruct.Create(*T1*, *T2*, *T3*) Method (*T1*, *T2*, *T3*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a new 3-tuple.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TupleStruct<T1, T2, T3> Create<T1, T2, T3>(
	T1 item1,
	T2 item2,
	T3 item3
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T1, T2, T3) ( 
	item1 As T1,
	item2 As T2,
	item3 As T3
) As TupleStruct(Of T1, T2, T3)
```

**F#**<br />
``` F#
static member Create : 
        item1 : 'T1 * 
        item2 : 'T2 * 
        item3 : 'T3 -> TupleStruct<'T1, 'T2, 'T3> 

```


#### Parameters
&nbsp;<dl><dt>item1</dt><dd>Type: *T1*<br />The value of the component 1 of the tuple.</dd><dt>item2</dt><dd>Type: *T2*<br />The value of the component 2 of the tuple.</dd><dt>item3</dt><dd>Type: *T3*<br />The value of the component 3 of the tuple.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of the component 1 of the tuple.</dd><dt>T2</dt><dd>The type of the component 2 of the tuple.</dd><dt>T3</dt><dd>The type of the component 3 of the tuple.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_TupleStruct_3">TupleStruct</a>(*T1*, *T2*, *T3*)<br />A 3-tuple whose value is (item1, item2).

## See Also


#### Reference
<a href="T_CodeJam_TupleStruct">TupleStruct Class</a><br /><a href="Overload_CodeJam_TupleStruct_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />