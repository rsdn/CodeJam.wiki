# MappingSchema.GetConvertExpression(*TFrom*, *TTo*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an expression that converts a value of type <i>TFrom</i> to <i>TTo</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Expression<Func<TFrom, TTo>> GetConvertExpression<TFrom, TTo>()

```

**VB**<br />
``` VB
Public Function GetConvertExpression(Of TFrom, TTo) As Expression(Of Func(Of TFrom, TTo))
```

**F#**<br />
``` F#
member GetConvertExpression : unit -> Expression<Func<'TFrom, 'TTo>> 

```


#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TFrom*, *TTo*))<br />Convert expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_GetConvertExpression">GetConvertExpression Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />