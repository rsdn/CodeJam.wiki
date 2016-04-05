# ExpressionHelper.GetProperty Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the property.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static PropertyInfo GetProperty(
	LambdaExpression expression
)
```

**VB**<br />
``` VB
Public Shared Function GetProperty ( 
	expression As LambdaExpression
) As PropertyInfo
```

**F#**<br />
``` F#
static member GetProperty : 
        expression : LambdaExpression -> PropertyInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">System.Linq.Expressions.LambdaExpression</a><br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ExpressionHelper">ExpressionHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />