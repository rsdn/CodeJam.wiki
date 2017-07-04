# CsvFormat.Print Method 
 

Prints full data table

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Print(
	TextWriter writer,
	IEnumerable<string[]> data,
	string indent = null,
	bool allowEscaping = true
)
```

**VB**<br />
``` VB
Public Shared Sub Print ( 
	writer As TextWriter,
	data As IEnumerable(Of String()),
	Optional indent As String = Nothing,
	Optional allowEscaping As Boolean = true
)
```

**F#**<br />
``` F#
static member Print : 
        writer : TextWriter * 
        data : IEnumerable<string[]> * 
        ?indent : string * 
        ?allowEscaping : bool 
(* Defaults:
        let _indent = defaultArg indent null
        let _allowEscaping = defaultArg allowEscaping true
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> to write to.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[])<br />Data to write.</dd><dt>indent (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The indent.</dd><dt>allowEscaping (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, allows values escaping.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_TableData_CsvFormat">CsvFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />