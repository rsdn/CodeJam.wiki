# InfoOf.Method Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the method.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static MethodInfo Method(
	[NotNullAttribute] Expression<Action> expression
)
```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function Method ( 
	<NotNullAttribute> expression As Expression(Of Action)
) As MethodInfo
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member Method : 
        [<NotNullAttribute>] expression : Expression<Action> -> MethodInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>)<br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />