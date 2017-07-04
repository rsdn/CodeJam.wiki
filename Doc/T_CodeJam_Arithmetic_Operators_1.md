# Operators(*T*) Class
 

Callbacks for common arithmetic actions. Look at OperatorsPerformanceTest to see why.

Callbacks for common arithmetic actions. Look at OperatorsPerformanceTest to see why.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Arithmetic.Operators(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class Operators<T>

```

**VB**<br />
``` VB
Public NotInheritable Class Operators(Of T)
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Operators<'T> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the operands.</dd></dl>&nbsp;
The Operators(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_AreEqual">AreEqual</a></td><td>
AreEqual operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_AreNotEqual">AreNotEqual</a></td><td>
AreNotEqual operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_BitwiseAnd">BitwiseAnd</a></td><td>
BitwiseAnd operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_BitwiseOr">BitwiseOr</a></td><td>
BitwiseOr operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Compare">Compare</a></td><td>
Comparison callback</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Div">Div</a></td><td>
Div operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_GreaterThan">GreaterThan</a></td><td>
GreaterThan operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
GreaterThanOrEqual operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_HasNaN">HasNaN</a></td><td>
Check for the NaN value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_HasNegativeInfinity">HasNegativeInfinity</a></td><td>
Check for the negative infinity value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_HasPositiveInfinity">HasPositiveInfinity</a></td><td>
Check for the positive infinity value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_LeftShift">LeftShift</a></td><td>
LeftShift operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_LessThan">LessThan</a></td><td>
LessThan operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_LessThanOrEqual">LessThanOrEqual</a></td><td>
LessThanOrEqual operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Minus">Minus</a></td><td>
Minus operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Modulo">Modulo</a></td><td>
Modulo operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Mul">Mul</a></td><td>
Mul operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_NaN">NaN</a></td><td>
NaN value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_NegativeInfinity">NegativeInfinity</a></td><td>
Negative infinity value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_OnesComplement">OnesComplement</a></td><td>
OnesComplement operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Plus">Plus</a></td><td>
Plus operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_PositiveInfinity">PositiveInfinity</a></td><td>
Positive infinity value</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_RightShift">RightShift</a></td><td>
RightShift operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_UnaryMinus">UnaryMinus</a></td><td>
UnaryMinus operator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Arithmetic_Operators_1_Xor">Xor</a></td><td>
Xor operator.</td></tr></table>&nbsp;
<a href="#operators(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Arithmetic">CodeJam.Arithmetic Namespace</a><br />