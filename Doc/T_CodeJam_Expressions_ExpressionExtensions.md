# ExpressionExtensions Class<a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">Expression</a> Extensions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Expressions.ExpressionExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Expressions">CodeJam.Expressions</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class ExpressionExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ExpressionExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type ExpressionExtensions =  class end
```

The ExpressionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Find">Find(Expression, Func(Expression, Boolean))</a></td><td>
Finds and expression in expression tree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Find_1">Find(Expression, Expression)</a></td><td>
Finds an expression in expression tree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetConstructor">GetConstructor</a></td><td>
Returns the constructor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetDebugView">GetDebugView</a></td><td>
Gets the DebugView internal property value of provided expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetField">GetField</a></td><td>
Returns the field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetFullPropertyName">GetFullPropertyName</a></td><td>
Returns a composited name of the property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMemberExpression">GetMemberExpression(Expression)</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMemberExpression_1">GetMemberExpression(LambdaExpression)</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMemberInfo">GetMemberInfo</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMembersInfo">GetMembersInfo</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMethod">GetMethod</a></td><td>
Returns the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetMethodName">GetMethodName</a></td><td>
Returns a name of the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetProperty">GetProperty</a></td><td>
Returns the property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_GetPropertyName">GetPropertyName</a></td><td>
Returns a name of the property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_ReplaceParameters">ReplaceParameters(LambdaExpression, Expression)</a></td><td>
Replaces lambda body parameter and returns modified body.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_ReplaceParameters_1">ReplaceParameters(LambdaExpression, Expression[])</a></td><td>
Replaces lambda body parameters and returns modified body.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Transform">Transform(Expression, Func(Expression, Expression))</a></td><td>
Tranforms original expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Transform__1">Transform(T)(T, Func(Expression, Expression))</a></td><td>
Tranforms original expression.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Visit">Visit(Expression, Action(Expression))</a></td><td>
Visits expression tree.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Expressions_ExpressionExtensions_Visit_1">Visit(Expression, Func(Expression, Boolean))</a></td><td>
Visits expression tree.</td></tr></table>&nbsp;
<a href="#expressionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Expressions">CodeJam.Expressions Namespace</a><br />