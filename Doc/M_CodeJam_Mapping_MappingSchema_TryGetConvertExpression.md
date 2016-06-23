# MappingSchema.TryGetConvertExpression Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an expression that converts a value of type <i>TFrom</i> to <i>TTo</i> or null.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected virtual LambdaExpression TryGetConvertExpression(
	Type from,
	Type to
)
```

**VB**<br />
``` VB
Protected Overridable Function TryGetConvertExpression ( 
	from As Type,
	to As Type
) As LambdaExpression
```

**F#**<br />
``` F#
abstract TryGetConvertExpression : 
        from : Type * 
        to : Type -> LambdaExpression 
override TryGetConvertExpression : 
        from : Type * 
        to : Type -> LambdaExpression 
```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert from.</dd><dt>to</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">LambdaExpression</a><br />Convert expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />