# CsvFormat.CreateFormatter Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates formatter for CSV.

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ITableDataFormatter CreateFormatter(
	bool allowEscaping = true
)
```

**VB**<br />
``` VB
Public Shared Function CreateFormatter ( 
	Optional allowEscaping As Boolean = true
) As ITableDataFormatter
```

**F#**<br />
``` F#
static member CreateFormatter : 
        ?allowEscaping : bool 
(* Defaults:
        let _allowEscaping = defaultArg allowEscaping true
*)
-> ITableDataFormatter 

```


#### Parameters
&nbsp;<dl><dt>allowEscaping (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, use escaping.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_TableData_ITableDataFormatter">ITableDataFormatter</a><br />Formatter instance

## See Also


#### Reference
<a href="T_CodeJam_TableData_CsvFormat">CsvFormat Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />