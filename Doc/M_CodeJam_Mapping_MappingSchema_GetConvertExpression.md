# MappingSchema.GetConvertExpression Method (Type, Type, Boolean, Boolean)
 

Returns an expression that converts a value of type <i>from</i> to <i>to</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public LambdaExpression GetConvertExpression(
	Type from,
	Type to,
	bool checkNull = true,
	bool createDefault = true
)
```

**VB**<br />
``` VB
Public Function GetConvertExpression ( 
	from As Type,
	to As Type,
	Optional checkNull As Boolean = true,
	Optional createDefault As Boolean = true
) As LambdaExpression
```

**F#**<br />
``` F#
member GetConvertExpression : 
        from : Type * 
        to : Type * 
        ?checkNull : bool * 
        ?createDefault : bool 
(* Defaults:
        let _checkNull = defaultArg checkNull true
        let _createDefault = defaultArg createDefault true
*)
-> LambdaExpression 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert from.</dd><dt>to</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert to.</dd><dt>checkNull (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If <i>true</i>, created expression checks input value for <i>null</i>.</dd><dt>createDefault (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If <i>true</i>, new expression is created.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">LambdaExpression</a><br />Convert expression.

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_GetConvertExpression">GetConvertExpression Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />