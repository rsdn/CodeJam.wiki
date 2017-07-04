# OperatorsFactory Class
 

Helper class to emit operators logic


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Arithmetic.OperatorsFactory<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class OperatorsFactory
```

**VB**<br />
``` VB
Public NotInheritable Class OperatorsFactory
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type OperatorsFactory =  class end
```

The OperatorsFactory type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_BinaryOperator__1">BinaryOperator(T)</a></td><td>
Binary operator factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_ClearFlagOperator__1">ClearFlagOperator(T)</a></td><td>
Emits code for (value & ~flag) operator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_Comparison__1">Comparison(T)</a></td><td>
Comparison factory method..</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_ComparisonOperator__1">ComparisonOperator(T)</a></td><td>
Compare operator factory method..</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_GetNaN__1">GetNaN(T)</a></td><td>
Returns the NaN value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_GetNegativeInfinity__1">GetNegativeInfinity(T)</a></td><td>
Returns the negative infinity value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_GetPositiveInfinity__1">GetPositiveInfinity(T)</a></td><td>
Returns the positive infinity value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_HasNaN__1">HasNaN(T)</a></td><td>
Determines whether the type has NaN value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_HasNegativeInfinity__1">HasNegativeInfinity(T)</a></td><td>
Determines whether the type has negative infinity value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_HasPositiveInfinity__1">HasPositiveInfinity(T)</a></td><td>
Determines whether the type has positive infinity value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_IsAnyFlagSetOperator__1">IsAnyFlagSetOperator(T)</a></td><td>
Emits code for (flag == 0) || ((value & flag) != 0) check.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_IsFlagSetOperator__1">IsFlagSetOperator(T)</a></td><td>
Emits code for (value & flag) == flag check.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_SetFlagOperator__1">SetFlagOperator(T)</a></td><td>
Emits code for (value | flag) operator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Arithmetic_OperatorsFactory_UnaryOperator__1">UnaryOperator(T)</a></td><td>
Unary operator factory method.</td></tr></table>&nbsp;
<a href="#operatorsfactory-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br />