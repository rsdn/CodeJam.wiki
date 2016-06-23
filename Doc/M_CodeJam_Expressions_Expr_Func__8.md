# Expr.Func(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *TResult*) Method (Expression(Func(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *TResult*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda expression.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression<Func<T1, T2, T3, T4, T5, T6, T7, TResult>> Func<T1, T2, T3, T4, T5, T6, T7, TResult>(
	Expression<Func<T1, T2, T3, T4, T5, T6, T7, TResult>> funcExpression
)

```

**VB**<br />
``` VB
Public Shared Function Func(Of T1, T2, T3, T4, T5, T6, T7, TResult) ( 
	funcExpression As Expression(Of Func(Of T1, T2, T3, T4, T5, T6, T7, TResult))
) As Expression(Of Func(Of T1, T2, T3, T4, T5, T6, T7, TResult))
```

**F#**<br />
``` F#
static member Func : 
        funcExpression : Expression<Func<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7, 'TResult>> -> Expression<Func<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7, 'TResult>> 

```


#### Parameters
&nbsp;<dl><dt>funcExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd289456" target="_blank">Func</a>(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *TResult*))<br />The lambda expression.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of argument #1.</dd><dt>T2</dt><dd>The type of argument #2.</dd><dt>T3</dt><dd>The type of argument #3.</dd><dt>T4</dt><dd>The type of argument #4.</dd><dt>T5</dt><dd>The type of argument #5.</dd><dt>T6</dt><dd>The type of argument #6.</dd><dt>T7</dt><dd>The type of argument #7.</dd><dt>TResult</dt><dd>The result type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd289456" target="_blank">Func</a>(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*, *TResult*))<br />The lambda expression passed.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_Expr">Expr Class</a><br /><a href="Overload_CodeJam_Expressions_Expr_Func">Func Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />