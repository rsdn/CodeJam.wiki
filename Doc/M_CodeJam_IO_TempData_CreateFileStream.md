# TempData.CreateFileStream Method (FileAccess)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates stream and returns disposable handler.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static FileStream CreateFileStream(
	FileAccess fileAccess = FileAccess.ReadWrite
)
```

**VB**<br />
``` VB
Public Shared Function CreateFileStream ( 
	Optional fileAccess As FileAccess = FileAccess.ReadWrite
) As FileStream
```

**F#**<br />
``` F#
static member CreateFileStream : 
        ?fileAccess : FileAccess 
(* Defaults:
        let _fileAccess = defaultArg fileAccess FileAccess.ReadWrite
*)
-> FileStream 

```


#### Parameters
&nbsp;<dl><dt>fileAccess (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">System.IO.FileAccess</a><br />\[Missing <param name="fileAccess"/> documentation for "M:CodeJam.IO.TempData.CreateFileStream(System.IO.FileAccess)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a><br />\[Missing <returns> documentation for "M:CodeJam.IO.TempData.CreateFileStream(System.IO.FileAccess)"\]

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="Overload_CodeJam_IO_TempData_CreateFileStream">CreateFileStream Overload</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />