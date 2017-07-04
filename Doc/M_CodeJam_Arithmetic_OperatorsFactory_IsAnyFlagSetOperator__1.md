# OperatorsFactory.IsAnyFlagSetOperator(*T*) Method 
 

Emits code for (flag == 0) || ((value & flag) != 0) check.

**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, T, bool> IsAnyFlagSetOperator<T>()

```

**VB**<br />
``` VB
Public Shared Function IsAnyFlagSetOperator(Of T) As Func(Of T, T, Boolean)
```

**F#**<br />
``` F#
static member IsAnyFlagSetOperator : unit -> Func<'T, 'T, bool> 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the operands</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*T*, *T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Callback for (flag == 0) || ((value & flag) != 0) check

## See Also


#### Reference
<a href="T_CodeJam_Arithmetic_OperatorsFactory">OperatorsFactory Class</a><br /><a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br />