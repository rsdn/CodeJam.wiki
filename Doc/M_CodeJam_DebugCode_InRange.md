# DebugCode.InRange Method (Int32, String, Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for the argument in range

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void InRange(
	int value,
	string argName,
	int fromValue,
	int toValue
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub InRange ( 
	value As Integer,
	argName As String,
	fromValue As Integer,
	toValue As Integer
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member InRange : 
        value : int * 
        argName : string * 
        fromValue : int * 
        toValue : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>fromValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />From value (inclusive).</dd><dt>toValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />To value (inclusive).</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_InRange">InRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />