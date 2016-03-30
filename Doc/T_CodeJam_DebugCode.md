# DebugCode Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Debug-time assertions class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.DebugCode<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class DebugCode
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class DebugCode
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<PublicAPIAttribute>]
type DebugCode =  class end
```

The DebugCode type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_AssertArgument">AssertArgument(Boolean, String, String)</a></td><td>
Assertion for the argument value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_AssertArgument_1">AssertArgument(Boolean, String, String, Object[])</a></td><td>
Assertion for the argument value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_AssertState">AssertState(Boolean, String)</a></td><td>
State assertion</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_AssertState_1">AssertState(Boolean, String, Object[])</a></td><td>
State assertion</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_NotNull__1">NotNull(T)(Nullable(T), String)</a></td><td>
Ensures that *arg* != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_NotNull__1_1">NotNull(T)(T, String)</a></td><td>
Ensures that *arg* != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_DebugCode_NotNullNorEmpty">NotNullNorEmpty</a></td><td>
Ensures that *arg* is not null nor empty</td></tr></table>&nbsp;
<a href="#debugcode-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_DebugCode_DebugCondition">DebugCondition</a></td><td>
Conditional symbol for debug builds.</td></tr></table>&nbsp;
<a href="#debugcode-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />