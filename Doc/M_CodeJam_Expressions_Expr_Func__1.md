# Expr.Func(*TResult*) Method (Expression(Func(*TResult*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda expression.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression<Func<TResult>> Func<TResult>(
	Expression<Func<TResult>> funcExpression
)

```

**VB**<br />
``` VB
Public Shared Function Func(Of TResult) ( 
	funcExpression As Expression(Of Func(Of TResult))
) As Expression(Of Func(Of TResult))
```

**F#**<br />
``` F#
static member Func : 
        funcExpression : Expression<Func<'TResult>> -> Expression<Func<'TResult>> 

```


#### Parameters
&nbsp;<dl><dt>funcExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*TResult*))<br />The lambda expression.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>The result type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*TResult*))<br />The lambda expression passed.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_Expr">Expr Class</a><br /><a href="Overload_CodeJam_Expressions_Expr_Func">Func Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />