# TableDataPrinter.Print Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Prints full CSV table

**Namespace:**&nbsp;<a href="N_CodeJam_TableData">CodeJam.TableData</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Print(
	this ITableDataFormatter formatter,
	TextWriter writer,
	IEnumerable<string[]> data,
	string indent = null
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Print ( 
	formatter As ITableDataFormatter,
	writer As TextWriter,
	data As IEnumerable(Of String()),
	Optional indent As String = Nothing
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Print : 
        formatter : ITableDataFormatter * 
        writer : TextWriter * 
        data : IEnumerable<string[]> * 
        ?indent : string 
(* Defaults:
        let _indent = defaultArg indent null
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>formatter</dt><dd>Type: <a href="T_CodeJam_TableData_ITableDataFormatter">CodeJam.TableData.ITableDataFormatter</a><br />\[Missing <param name="formatter"/> documentation for "M:CodeJam.TableData.TableDataPrinter.Print(CodeJam.TableData.ITableDataFormatter,System.IO.TextWriter,System.Collections.Generic.IEnumerable{System.String[]},System.String)"\]</dd><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />\[Missing <param name="writer"/> documentation for "M:CodeJam.TableData.TableDataPrinter.Print(CodeJam.TableData.ITableDataFormatter,System.IO.TextWriter,System.Collections.Generic.IEnumerable{System.String[]},System.String)"\]</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[])<br />\[Missing <param name="data"/> documentation for "M:CodeJam.TableData.TableDataPrinter.Print(CodeJam.TableData.ITableDataFormatter,System.IO.TextWriter,System.Collections.Generic.IEnumerable{System.String[]},System.String)"\]</dd><dt>indent (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="indent"/> documentation for "M:CodeJam.TableData.TableDataPrinter.Print(CodeJam.TableData.ITableDataFormatter,System.IO.TextWriter,System.Collections.Generic.IEnumerable{System.String[]},System.String)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_TableData_ITableDataFormatter">ITableDataFormatter</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_TableData_TableDataPrinter">TableDataPrinter Class</a><br /><a href="N_CodeJam_TableData">CodeJam.TableData Namespace</a><br />