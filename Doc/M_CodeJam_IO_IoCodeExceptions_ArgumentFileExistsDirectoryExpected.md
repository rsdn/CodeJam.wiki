# IoCodeExceptions.ArgumentFileExistsDirectoryExpected Method 
 

Creates  for missing directory when there is a file.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static DirectoryNotFoundException ArgumentFileExistsDirectoryExpected(
	string argumentName,
	string directoryPath
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentFileExistsDirectoryExpected ( 
	argumentName As String,
	directoryPath As String
) As DirectoryNotFoundException
```

**F#**<br />
``` F#
static member ArgumentFileExistsDirectoryExpected : 
        argumentName : string * 
        directoryPath : string -> DirectoryNotFoundException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>directoryPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The directory being checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">DirectoryNotFoundException</a><br />Initialized instance of .

## See Also


#### Reference
<a href="T_CodeJam_IO_IoCodeExceptions">IoCodeExceptions Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">System.IO.DirectoryNotFoundException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/df5tffh6" target="_blank">System.IO.DirectoryNotFoundException</a><br />