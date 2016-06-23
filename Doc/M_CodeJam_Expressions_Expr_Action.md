# Expr.Action Method (Expression(Action))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda expression.

**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression<Action> Action(
	Expression<Action> actionExpression
)
```

**VB**<br />
``` VB
Public Shared Function Action ( 
	actionExpression As Expression(Of Action)
) As Expression(Of Action)
```

**F#**<br />
``` F#
static member Action : 
        actionExpression : Expression<Action> -> Expression<Action> 

```


#### Parameters
&nbsp;<dl><dt>actionExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>)<br />The lambda expression.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>)<br />The lambda expression passed.

## See Also


#### Reference
<a href="T_CodeJam_Expressions_Expr">Expr Class</a><br /><a href="Overload_CodeJam_Expressions_Expr_Action">Action Overload</a><br /><a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />