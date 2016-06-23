# MappingSchema.SetConvertExpression Method (Type, Type, LambdaExpression, Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds an expression that converts a value of type <i>fromType</i> to <i>toType</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void SetConvertExpression(
	Type fromType,
	Type toType,
	LambdaExpression expr,
	bool addNullCheck = true
)
```

**VB**<br />
``` VB
Public Sub SetConvertExpression ( 
	fromType As Type,
	toType As Type,
	expr As LambdaExpression,
	Optional addNullCheck As Boolean = true
)
```

**F#**<br />
``` F#
member SetConvertExpression : 
        fromType : Type * 
        toType : Type * 
        expr : LambdaExpression * 
        ?addNullCheck : bool 
(* Defaults:
        let _addNullCheck = defaultArg addNullCheck true
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>fromType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert from.</dd><dt>toType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to convert to.</dd><dt>expr</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359520" target="_blank">System.Linq.Expressions.LambdaExpression</a><br />Expression to set.</dd><dt>addNullCheck (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If <i>true</i>, adds an expression to check null value.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_MappingSchema">MappingSchema Class</a><br /><a href="Overload_CodeJam_Mapping_MappingSchema_SetConvertExpression">SetConvertExpression Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />