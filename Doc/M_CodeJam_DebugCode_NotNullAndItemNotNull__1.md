# DebugCode.NotNullAndItemNotNull(*T*) Method 
 

Ensures that *arg* and its all items != `null`

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void NotNullAndItemNotNull<T>(
	IEnumerable<T> arg,
	string argName
)
where T : class

```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub NotNullAndItemNotNull(Of T As Class) ( 
	arg As IEnumerable(Of T),
	argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member NotNullAndItemNotNull : 
        arg : IEnumerable<'T> * 
        argName : string -> unit  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The argument.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the value. Auto-inferred in most cases</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />