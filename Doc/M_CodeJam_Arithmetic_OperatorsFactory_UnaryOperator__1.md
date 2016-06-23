# OperatorsFactory.UnaryOperator(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Unary operator factory method.

**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<T, T> UnaryOperator<T>(
	ExpressionType operatorType
)

```

**VB**<br />
``` VB
Public Shared Function UnaryOperator(Of T) ( 
	operatorType As ExpressionType
) As Func(Of T, T)
```

**F#**<br />
``` F#
static member UnaryOperator : 
        operatorType : ExpressionType -> Func<'T, 'T> 

```


#### Parameters
&nbsp;<dl><dt>operatorType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb361179" target="_blank">System.Linq.Expressions.ExpressionType</a><br />Type of the operator.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the operand</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, *T*)<br />Callback for the operator

## See Also


#### Reference
<a href="T_CodeJam_Arithmetic_OperatorsFactory">OperatorsFactory Class</a><br /><a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br />