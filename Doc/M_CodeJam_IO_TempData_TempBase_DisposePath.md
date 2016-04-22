# TempData.TempBase.DisposePath Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Temp path disposal

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected abstract void DisposePath(
	string path,
	bool disposing
)
```

**VB**<br />
``` VB
Protected MustOverride Sub DisposePath ( 
	path As String,
	disposing As Boolean
)
```

**F#**<br />
``` F#
abstract DisposePath : 
        path : string * 
        disposing : bool -> unit 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd><dt>disposing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to release both managed and unmanaged resources; `false` to release only unmanaged resources.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData_TempBase">TempData.TempBase Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />