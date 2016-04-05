# InfoOf.Method Method (Expression(Func(Object)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the method.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MethodInfo Method(
	Expression<Func<Object>> expression
)
```

**VB**<br />
``` VB
Public Shared Function Method ( 
	expression As Expression(Of Func(Of Object))
) As MethodInfo
```

**F#**<br />
``` F#
static member Method : 
        expression : Expression<Func<Object>> -> MethodInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))<br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Method">Method Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />