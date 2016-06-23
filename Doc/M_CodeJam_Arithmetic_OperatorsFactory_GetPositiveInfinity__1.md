# OperatorsFactory.GetPositiveInfinity(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the positive infinity value.

**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetPositiveInfinity<T>()

```

**VB**<br />
``` VB
Public Shared Function GetPositiveInfinity(Of T) As T
```

**F#**<br />
``` F#
static member GetPositiveInfinity : unit -> 'T 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type to get value for.</dd></dl>

#### Return Value
Type: *T*<br />The positive infinity value or  if the type has no corresponding value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Thrown if the type has no corresponding value.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Arithmetic_OperatorsFactory">OperatorsFactory Class</a><br /><a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">System.NotSupportedException</a><br />