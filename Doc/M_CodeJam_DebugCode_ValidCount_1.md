# DebugCode.ValidCount Method (Int32, String, Int32)
 

Asserts if the passed value is not a valid count.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void ValidCount(
	int count,
	string argName,
	int length
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub ValidCount ( 
	count As Integer,
	argName As String,
	length As Integer
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member ValidCount : 
        count : int * 
        argName : string * 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The count value.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the argument.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_ValidCount">ValidCount Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />