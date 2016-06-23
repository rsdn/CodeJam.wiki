# MappingSchema.SetConvertExpression(*TFrom*, *TTo*) Method (Expression(Func(*TFrom*, *TTo*)), Expression(Func(*TFrom*, *TTo*)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetConvertExpression<TFrom, TTo>(
	Expression<Func<TFrom, TTo>> checkNullExpr,
	Expression<Func<TFrom, TTo>> expr
)

```

**VB**<br />
``` VB
Public Sub SetConvertExpression(Of TFrom, TTo) ( 
	checkNullExpr As Expression(Of Func(Of TFrom, TTo)),
	expr As Expression(Of Func(Of TFrom, TTo))
)
```

**F#**<br />
``` F#
member SetConvertExpression : 
        checkNullExpr : Expression<Func<'TFrom, 'TTo>> * 
        expr : Expression<Func<'TFrom, 'TTo>> -> unit 

```


#### Parameters
&nbsp;<dl><dt>checkNullExpr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TFrom*, *TTo*))<br />Null check expression.</dd><dt>expr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TFrom*, *TTo*))<br />Convert expression.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_SetConvertExpression">SetConvertExpression Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />