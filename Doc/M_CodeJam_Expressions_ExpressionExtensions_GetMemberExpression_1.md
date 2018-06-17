# ExpressionExtensions.GetMemberExpression Method (LambdaExpression)
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static MemberExpression GetMemberExpression(
	this LambdaExpression expression
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMemberExpression ( 
	expression As LambdaExpression
) As MemberExpression
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetMemberExpression : 
        expression : LambdaExpression -> MemberExpression 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">System.Linq.Expressions.LambdaExpression</a><br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb353260" target="_blank">MemberExpression</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">LambdaExpression</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_ExpressionExtensions">ExpressionExtensions Class</a><br /><a href="Overload_CodeJam_Expressions_ExpressionExtensions_GetMemberExpression">GetMemberExpression Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />