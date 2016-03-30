# CodeExceptions.Unreachable Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Used to be thrown in places expected to be unreachable.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[StringFormatMethodAttribute("messageFormat")]
[NotNullAttribute]
public static NotSupportedException Unreachable(
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
```

**VB**<br />
``` VB
<StringFormatMethodAttribute("messageFormat")>
<NotNullAttribute>
Public Shared Function Unreachable ( 
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
) As NotSupportedException
```

**F#**<br />
``` F#
[<StringFormatMethodAttribute("messageFormat")>]
[<NotNullAttribute>]
static member Unreachable : 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> NotSupportedException 

```


#### Parameters
&nbsp;<dl><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.CodeExceptions.Unreachable(System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.CodeExceptions.Unreachable(System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.Unreachable(System.String,System.Object[])"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />