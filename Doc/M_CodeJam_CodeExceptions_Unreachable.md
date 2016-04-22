# CodeExceptions.Unreachable Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Used to be thrown in places expected to be unreachable.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static NotSupportedException Unreachable(
	string messageFormat,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Shared Function Unreachable ( 
	messageFormat As String,
	ParamArray args As Object()
) As NotSupportedException
```

**F#**<br />
``` F#
static member Unreachable : 
        messageFormat : string * 
        args : Object[] -> NotSupportedException 

```


#### Parameters
&nbsp;<dl><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">System.ObjectDisposedException</a><br />