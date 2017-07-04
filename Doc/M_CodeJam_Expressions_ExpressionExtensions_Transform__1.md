# ExpressionExtensions.Transform(*T*) Method (*T*, Func(Expression, Expression))
 

Tranforms original expression.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static T Transform<T>(
	this T expr,
	Func<Expression, Expression> func
)
where T : LambdaExpression

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Transform(Of T As LambdaExpression) ( 
	expr As T,
	func As Func(Of Expression, Expression)
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Transform : 
        expr : 'T * 
        func : Func<Expression, Expression> -> 'T  when 'T : LambdaExpression

```


#### Parameters
&nbsp;<dl><dt>expr</dt><dd>Type: *T*<br />Expression to transform.</dd><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>, <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a>)<br />Transform function.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Expressions.ExpressionExtensions.Transform``1(``0,System.Func{System.Linq.Expressions.Expression,System.Linq.Expressions.Expression})"\]</dd></dl>

#### Return Value
Type: *T*<br />Modified expression.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_ExpressionExtensions">ExpressionExtensions Class</a><br /><a href="Overload_CodeJam_Expressions_ExpressionExtensions_Transform">Transform Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />