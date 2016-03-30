# TempData.CreateFile Method (String, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates temp file and return disposable handle.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TempData.TempFile CreateFile(
	[NotNullAttribute] string dirPath,
	[CanBeNullAttribute] string fileName = null
)
```

**VB**<br />
``` VB
Public Shared Function CreateFile ( 
	<NotNullAttribute> dirPath As String,
	<CanBeNullAttribute> Optional fileName As String = Nothing
) As TempData.TempFile
```

**F#**<br />
``` F#
static member CreateFile : 
        [<NotNullAttribute>] dirPath : string * 
        [<CanBeNullAttribute>] ?fileName : string 
(* Defaults:
        let _fileName = defaultArg fileName null
*)
-> TempData.TempFile 

```


#### Parameters
&nbsp;<dl><dt>dirPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="dirPath"/> documentation for "M:CodeJam.IO.TempData.CreateFile(System.String,System.String)"\]</dd><dt>fileName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="fileName"/> documentation for "M:CodeJam.IO.TempData.CreateFile(System.String,System.String)"\]</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_IO_TempData_TempFile">TempData.TempFile</a><br />\[Missing <returns> documentation for "M:CodeJam.IO.TempData.CreateFile(System.String,System.String)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*dirPath* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="Overload_CodeJam_IO_TempData_CreateFile">CreateFile Overload</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />