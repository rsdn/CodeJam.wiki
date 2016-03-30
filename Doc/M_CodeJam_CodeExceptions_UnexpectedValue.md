# CodeExceptions.UnexpectedValue Method (String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates . Used to be thrown from default: switch clause

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[StringFormatMethodAttribute("messageFormat")]
[NotNullAttribute]
public static InvalidOperationException UnexpectedValue(
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
```

**VB**<br />
``` VB
<StringFormatMethodAttribute("messageFormat")>
<NotNullAttribute>
Public Shared Function UnexpectedValue ( 
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
) As InvalidOperationException
```

**F#**<br />
``` F#
[<StringFormatMethodAttribute("messageFormat")>]
[<NotNullAttribute>]
static member UnexpectedValue : 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> InvalidOperationException 

```


#### Parameters
&nbsp;<dl><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.CodeExceptions.UnexpectedValue(System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.CodeExceptions.UnexpectedValue(System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.UnexpectedValue(System.String,System.Object[])"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_UnexpectedValue">UnexpectedValue Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">System.InvalidOperationException</a><br />