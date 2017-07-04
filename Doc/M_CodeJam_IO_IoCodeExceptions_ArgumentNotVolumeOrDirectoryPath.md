# IoCodeExceptions.ArgumentNotVolumeOrDirectoryPath Method 
 

Creates  if path does not ends with one of path separator chars.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentException ArgumentNotVolumeOrDirectoryPath(
	string argumentName,
	string path
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentNotVolumeOrDirectoryPath ( 
	argumentName As String,
	path As String
) As ArgumentException
```

**F#**<br />
``` F#
static member ArgumentNotVolumeOrDirectoryPath : 
        argumentName : string * 
        path : string -> ArgumentException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path being checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />Initialized instance of <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a>.

## See Also


#### Reference
<a href="T_CodeJam_IO_IoCodeExceptions">IoCodeExceptions Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br />