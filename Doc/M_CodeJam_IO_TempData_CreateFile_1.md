# TempData.CreateFile Method (String)
 

Creates temp file and return disposable handle.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TempData.TempFile CreateFile(
	string dirPath
)
```

**VB**<br />
``` VB
Public Shared Function CreateFile ( 
	dirPath As String
) As TempData.TempFile
```

**F#**<br />
``` F#
static member CreateFile : 
        dirPath : string -> TempData.TempFile 

```


#### Parameters
&nbsp;<dl><dt>dirPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The dir path.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_IO_TempData_TempFile">TempData.TempFile</a><br />Temp file to be freed on dispose.

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="Overload_CodeJam_IO_TempData_CreateFile">CreateFile Overload</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />