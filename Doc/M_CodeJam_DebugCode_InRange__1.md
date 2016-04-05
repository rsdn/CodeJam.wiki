# DebugCode.InRange(*T*) Method (*T*, String, *T*, *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for the argument in range

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void InRange<T>(
	T value,
	string argName,
	T fromValue,
	T toValue
)

```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub InRange(Of T) ( 
	value As T,
	argName As String,
	fromValue As T,
	toValue As T
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member InRange : 
        value : 'T * 
        argName : string * 
        fromValue : 'T * 
        toValue : 'T -> unit 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />\[Missing <param name="value"/> documentation for "M:CodeJam.DebugCode.InRange``1(``0,System.String,``0,``0)"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.InRange``1(``0,System.String,``0,``0)"\]</dd><dt>fromValue</dt><dd>Type: *T*<br />\[Missing <param name="fromValue"/> documentation for "M:CodeJam.DebugCode.InRange``1(``0,System.String,``0,``0)"\]</dd><dt>toValue</dt><dd>Type: *T*<br />\[Missing <param name="toValue"/> documentation for "M:CodeJam.DebugCode.InRange``1(``0,System.String,``0,``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_InRange">InRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />