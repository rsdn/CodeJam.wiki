# ExpressionHelper.GetPropertyName Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a name of the property.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetPropertyName(
	LambdaExpression expression
)
```

**VB**<br />
``` VB
Public Shared Function GetPropertyName ( 
	expression As LambdaExpression
) As String
```

**F#**<br />
``` F#
static member GetPropertyName : 
        expression : LambdaExpression -> string 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">System.Linq.Expressions.LambdaExpression</a><br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A name of the property.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ExpressionHelper">ExpressionHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />