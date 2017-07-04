# TempData.CreateDirectory Method (String, String)
 

Creates temp directory and returns <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> to free it.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TempData.TempDirectory CreateDirectory(
	string dirPath,
	string directoryName
)
```

**VB**<br />
``` VB
Public Shared Function CreateDirectory ( 
	dirPath As String,
	directoryName As String
) As TempData.TempDirectory
```

**F#**<br />
``` F#
static member CreateDirectory : 
        dirPath : string * 
        directoryName : string -> TempData.TempDirectory 

```


#### Parameters
&nbsp;<dl><dt>dirPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dir path.</dd><dt>directoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the temp directory.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_IO_TempData_TempDirectory">TempData.TempDirectory</a><br />Temp directory to be freed on dispose.

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="Overload_CodeJam_IO_TempData_CreateDirectory">CreateDirectory Overload</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />