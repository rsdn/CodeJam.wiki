# IoCodeExceptions.IOException Method 
 

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IOException IOException(
	string messageFormat,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Shared Function IOException ( 
	messageFormat As String,
	ParamArray args As Object()
) As IOException
```

**F#**<br />
``` F#
static member IOException : 
        messageFormat : string * 
        args : Object[] -> IOException 

```


#### Parameters
&nbsp;<dl><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a><br />Initialized instance of IOException(String, Object[]).

## See Also


#### Reference
<a href="T_CodeJam_IO_IoCodeExceptions">IoCodeExceptions Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />IoCodeExceptions.IOException(String, Object[])<br />