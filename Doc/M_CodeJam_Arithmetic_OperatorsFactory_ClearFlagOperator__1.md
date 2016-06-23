# OperatorsFactory.ClearFlagOperator(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Emits code for (value & ~flag) operator.

**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, T, T> ClearFlagOperator<T>()

```

**VB**<br />
``` VB
Public Shared Function ClearFlagOperator(Of T) As Func(Of T, T, T)
```

**F#**<br />
``` F#
static member ClearFlagOperator : unit -> Func<'T, 'T, 'T> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the operands</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*T*, *T*, *T*)<br />Callback for (value & ~flag) operator.

## See Also


#### Reference
<a href="T_CodeJam_Arithmetic_OperatorsFactory">OperatorsFactory Class</a><br /><a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br />