# CodeExceptions.Argument Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[StringFormatMethodAttribute("messageFormat")]
[NotNullAttribute]
public static ArgumentException Argument(
	[NotNullAttribute][InvokerParameterNameAttribute] string argumentName,
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
```

**VB**<br />
``` VB
<StringFormatMethodAttribute("messageFormat")>
<NotNullAttribute>
Public Shared Function Argument ( 
	<NotNullAttribute><InvokerParameterNameAttribute> argumentName As String,
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
) As ArgumentException
```

**F#**<br />
``` F#
[<StringFormatMethodAttribute("messageFormat")>]
[<NotNullAttribute>]
static member Argument : 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argumentName : string * 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> ArgumentException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argumentName"/> documentation for "M:CodeJam.CodeExceptions.Argument(System.String,System.String,System.Object[])"\]</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.CodeExceptions.Argument(System.String,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.CodeExceptions.Argument(System.String,System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.Argument(System.String,System.String,System.Object[])"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br />