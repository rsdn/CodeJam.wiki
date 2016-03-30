# CodeExceptions.ArgumentNull Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public static ArgumentNullException ArgumentNull(
	[NotNullAttribute][InvokerParameterNameAttribute] string argumentName
)
```

**VB**<br />
``` VB
<NotNullAttribute>
Public Shared Function ArgumentNull ( 
	<NotNullAttribute><InvokerParameterNameAttribute> argumentName As String
) As ArgumentNullException
```

**F#**<br />
``` F#
[<NotNullAttribute>]
static member ArgumentNull : 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argumentName : string -> ArgumentNullException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argumentName"/> documentation for "M:CodeJam.CodeExceptions.ArgumentNull(System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.ArgumentNull(System.String)"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">System.ArgumentNullException</a><br />