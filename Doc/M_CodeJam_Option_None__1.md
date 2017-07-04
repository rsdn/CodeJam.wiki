# Option.None(*T*) Method 
 

Returns instance of <a href="T_CodeJam_Option">Option</a> without value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Option<T> None<T>()

```

**VB**<br />
``` VB
Public Shared Function None(Of T) As Option(Of T)
```

**F#**<br />
``` F#
static member None : unit -> Option<'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Option_1">Option</a>(*T*)<br />Instance without value.

## Remarks
None value is singleton.

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />