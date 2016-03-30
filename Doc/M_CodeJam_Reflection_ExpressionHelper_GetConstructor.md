# ExpressionHelper.GetConstructor Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the contsructor.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static ConstructorInfo GetConstructor(
	[NotNullAttribute] LambdaExpression expression
)
```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function GetConstructor ( 
	<NotNullAttribute> expression As LambdaExpression
) As ConstructorInfo
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member GetConstructor : 
        [<NotNullAttribute>] expression : LambdaExpression -> ConstructorInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">System.Linq.Expressions.LambdaExpression</a><br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ExpressionHelper">ExpressionHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />