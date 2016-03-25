# TupleStruct.Create(*T1*, *T2*) Method (*T1*, *T2*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a new 2-tuple.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TupleStruct<T1, T2> Create<T1, T2>(
	T1 item1,
	T2 item2
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T1, T2) ( 
	item1 As T1,
	item2 As T2
) As TupleStruct(Of T1, T2)
```

**F#**<br />
``` F#
static member Create : 
        item1 : 'T1 * 
        item2 : 'T2 -> TupleStruct<'T1, 'T2> 

```


#### Parameters
&nbsp;<dl><dt>item1</dt><dd>Type: *T1*<br />The value of the component 1 of the tuple.</dd><dt>item2</dt><dd>Type: *T2*<br />The value of the component 2 of the tuple.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of the component 1 of the tuple.</dd><dt>T2</dt><dd>The type of the component 2 of the tuple.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_TupleStruct_2">TupleStruct</a>(*T1*, *T2*)<br />A 2-tuple whose value is (item1, item2).

## See Also


#### Reference
<a href="T_CodeJam_TupleStruct">TupleStruct Class</a><br /><a href="Overload_CodeJam_TupleStruct_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />