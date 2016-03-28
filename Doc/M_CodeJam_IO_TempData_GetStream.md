# TempData.GetStream Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates stream and returns disposable handler.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TempData.TempStream GetStream(
	FileAccess fileAccess = FileAccess.ReadWrite
)
```

**VB**<br />
``` VB
Public Shared Function GetStream ( 
	Optional fileAccess As FileAccess = FileAccess.ReadWrite
) As TempData.TempStream
```

**F#**<br />
``` F#
static member GetStream : 
        ?fileAccess : FileAccess 
(* Defaults:
        let _fileAccess = defaultArg fileAccess FileAccess.ReadWrite
*)
-> TempData.TempStream 

```


#### Parameters
&nbsp;<dl><dt>fileAccess (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">System.IO.FileAccess</a><br />\[Missing <param name="fileAccess"/> documentation for "M:CodeJam.IO.TempData.GetStream(System.IO.FileAccess)"\]</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_IO_TempData_TempStream">TempData.TempStream</a><br />\[Missing <returns> documentation for "M:CodeJam.IO.TempData.GetStream(System.IO.FileAccess)"\]

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />