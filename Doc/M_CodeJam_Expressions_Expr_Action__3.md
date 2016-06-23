# Expr.Action(*T1*, *T2*, *T3*) Method (Expression(Action(*T1*, *T2*, *T3*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda expression.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression<Action<T1, T2, T3>> Action<T1, T2, T3>(
	Expression<Action<T1, T2, T3>> actionExpression
)

```

**VB**<br />
``` VB
Public Shared Function Action(Of T1, T2, T3) ( 
	actionExpression As Expression(Of Action(Of T1, T2, T3))
) As Expression(Of Action(Of T1, T2, T3))
```

**F#**<br />
``` F#
static member Action : 
        actionExpression : Expression<Action<'T1, 'T2, 'T3>> -> Expression<Action<'T1, 'T2, 'T3>> 

```


#### Parameters
&nbsp;<dl><dt>actionExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549392" target="_blank">Action</a>(*T1*, *T2*, *T3*))<br />The lambda expression.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of argument #1.</dd><dt>T2</dt><dd>The type of argument #2.</dd><dt>T3</dt><dd>The type of argument #3.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549392" target="_blank">Action</a>(*T1*, *T2*, *T3*))<br />The lambda expression passed.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_Expr">Expr Class</a><br /><a href="Overload_CodeJam_Expressions_Expr_Action">Action Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />