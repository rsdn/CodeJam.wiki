# EnumHelper.GetPairs(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrievies an array of name/value pairs in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static KeyValuePair<string, T>[] GetPairs<T>()
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetPairs(Of T As {Structure, New}) As KeyValuePair(Of String, T)()
```

**F#**<br />
``` F#
static member GetPairs : unit -> KeyValuePair<string, 'T>[]  when 'T : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, *T*)[]<br />An array of the names of the constants in a specified enumeration.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />