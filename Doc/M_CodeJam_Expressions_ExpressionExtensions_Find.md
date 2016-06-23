# ExpressionExtensions.Find Method (Expression, Func(Expression, Boolean))
 _**\[This is preliminary documentation and is subject to change.\]**_

Finds and expression in expression tree.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression Find(
	this Expression expr,
	Func<Expression, bool> func
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Find ( 
	expr As Expression,
	func As Func(Of Expression, Boolean)
) As Expression
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Find : 
        expr : Expression * 
        func : Func<Expression, bool> -> Expression 

```


#### Parameters
&nbsp;<dl><dt>expr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">System.Linq.Expressions.Expression</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a> to VisitInternal.</dd><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Find function. Return true if expression is found.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a><br />\[Missing <returns> documentation for "M:CodeJam.Expressions.ExpressionExtensions.Find(System.Linq.Expressions.Expression,System.Func{System.Linq.Expressions.Expression,System.Boolean})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_ExpressionExtensions">ExpressionExtensions Class</a><br /><a href="Overload_CodeJam_Expressions_ExpressionExtensions_Find">Find Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />