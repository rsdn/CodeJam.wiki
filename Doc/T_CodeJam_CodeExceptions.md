# CodeExceptions Class
 

Exception factory class


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.CodeExceptions<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class CodeExceptions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class CodeExceptions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type CodeExceptions =  class end
```

The CodeExceptions type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_CodeExceptions_BreakOnException">BreakOnException</a></td><td>
If true, breaks execution if debugger is attached and assertion is failed. Enabled by default.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_CodeExceptions_CodeTraceSource">CodeTraceSource</a></td><td>
Returns trace source for code exceptions.</td></tr></table>&nbsp;
<a href="#codeexceptions-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_Argument">Argument</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentItemNull">ArgumentItemNull</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentNull">ArgumentNull</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentNullOrEmpty">ArgumentNullOrEmpty</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for empty string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentNullOrWhiteSpace">ArgumentNullOrWhiteSpace</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for empty (or whitespace) string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentOutOfRange">ArgumentOutOfRange(String, Double, Double, Double)</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentOutOfRange_1">ArgumentOutOfRange(String, Int32, Int32, Int32)</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ArgumentOutOfRange__1">ArgumentOutOfRange(T)(String, T, T, T)</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_BreakIfAttached">BreakIfAttached</a></td><td>
BreaksExecution if debugger attached.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_IndexOutOfRange">IndexOutOfRange</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_InvalidOperation">InvalidOperation</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ObjectDisposed">ObjectDisposed(Type)</a></td><td>
Throw this if the object is disposed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_ObjectDisposed_1">ObjectDisposed(Type, String, Object[])</a></td><td>
Throw this if the object is disposed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_UnexpectedArgumentValue__1">UnexpectedArgumentValue(T)(String, T)</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>. Used to be thrown from the default: switch clause</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_UnexpectedArgumentValue__1_1">UnexpectedArgumentValue(T)(String, T, String, Object[])</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>. Used to be thrown from default: switch clause</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_UnexpectedValue">UnexpectedValue(String, Object[])</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>. Used to be thrown from default: switch clause</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_UnexpectedValue__1">UnexpectedValue(T)(T)</a></td><td>
Creates <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>. Used to be thrown from the default: switch clause</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_CodeExceptions_Unreachable">Unreachable</a></td><td>
Used to be thrown in places expected to be unreachable.</td></tr></table>&nbsp;
<a href="#codeexceptions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />