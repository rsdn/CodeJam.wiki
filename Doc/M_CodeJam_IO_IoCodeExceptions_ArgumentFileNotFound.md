# IoCodeExceptions.ArgumentFileNotFound Method 
 

Creates  for missing file.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static FileNotFoundException ArgumentFileNotFound(
	string argumentName,
	string filePath
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentFileNotFound ( 
	argumentName As String,
	filePath As String
) As FileNotFoundException
```

**F#**<br />
``` F#
static member ArgumentFileNotFound : 
        argumentName : string * 
        filePath : string -> FileNotFoundException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file being checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a><br />Initialized instance of .

## See Also


#### Reference
<a href="T_CodeJam_IO_IoCodeExceptions">IoCodeExceptions Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">System.IO.FileNotFoundException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">System.IO.FileNotFoundException</a><br />