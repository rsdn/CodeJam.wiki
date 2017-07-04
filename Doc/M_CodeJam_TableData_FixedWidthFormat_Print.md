# FixedWidthFormat.Print Method 
 

Prints full data table

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Print(
	TextWriter writer,
	IEnumerable<string[]> data,
	int[] widths,
	string indent = null
)
```

**VB**<br />
``` VB
Public Shared Sub Print ( 
	writer As TextWriter,
	data As IEnumerable(Of String()),
	widths As Integer(),
	Optional indent As String = Nothing
)
```

**F#**<br />
``` F#
static member Print : 
        writer : TextWriter * 
        data : IEnumerable<string[]> * 
        widths : int[] * 
        ?indent : string 
(* Defaults:
        let _indent = defaultArg indent null
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> to write to.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[])<br />Data to write.</dd><dt>widths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Array of column widths</dd><dt>indent (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The indent.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_TableData_FixedWidthFormat">FixedWidthFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />