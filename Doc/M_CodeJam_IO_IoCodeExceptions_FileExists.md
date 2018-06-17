# IoCodeExceptions.FileExists Method 
 

Creates <a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException(String, Object[])</a> for file that should not exist.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static IOException FileExists(
	string filePath
)
```

**VB**<br />
``` VB
Public Shared Function FileExists ( 
	filePath As String
) As IOException
```

**F#**<br />
``` F#
static member FileExists : 
        filePath : string -> IOException 

```


#### Parameters
&nbsp;<dl><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file being checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a><br />Initialized instance of <a href="M_CodeJam_IO_IoCodeExceptions_IOException">IOException(String, Object[])</a>.

## See Also


#### Reference
<a href="T_CodeJam_IO_IoCodeExceptions">IoCodeExceptions Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />