# MappingSchema.SetConvertExpression(*TFrom*, *TTo*) Method (Expression(Func(*TFrom*, *TTo*)), Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetConvertExpression<TFrom, TTo>(
	Expression<Func<TFrom, TTo>> expr,
	bool addNullCheck = true
)

```

**VB**<br />
``` VB
Public Sub SetConvertExpression(Of TFrom, TTo) ( 
	expr As Expression(Of Func(Of TFrom, TTo)),
	Optional addNullCheck As Boolean = true
)
```

**F#**<br />
``` F#
member SetConvertExpression : 
        expr : Expression<Func<'TFrom, 'TTo>> * 
        ?addNullCheck : bool 
(* Defaults:
        let _addNullCheck = defaultArg addNullCheck true
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>expr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TFrom*, *TTo*))<br />Expression to set.</dd><dt>addNullCheck (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If <i>true</i>, adds an expression to check null value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_SetConvertExpression">SetConvertExpression Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />