# Option.Create(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Create instance of <a href="T_CodeJam_Option_1">Option(T)</a>

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Option<T> Create<T>(
	T value
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T) ( 
	value As T
) As Option(Of T)
```

**F#**<br />
``` F#
static member Create : 
        value : 'T -> Option<'T> 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />Value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Option_1">Option</a>(*T*)<br />New instance of <a href="T_CodeJam_Option_1">Option(T)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />