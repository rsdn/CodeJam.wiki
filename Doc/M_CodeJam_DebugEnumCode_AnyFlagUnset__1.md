# DebugEnumCode.AnyFlagUnset(*TEnum*) Method 
 

Asserts that any bit from specified argument flag is not set.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void AnyFlagUnset<TEnum>(
	TEnum value,
	string argName,
	TEnum flags
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub AnyFlagUnset(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	value As TEnum,
	argName As String,
	flags As TEnum
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member AnyFlagUnset : 
        value : 'TEnum * 
        argName : string * 
        flags : 'TEnum -> unit  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The argument.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>flags</dt><dd>Type: *TEnum*<br />The bitwise combinations of the flags.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum value.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugEnumCode">DebugEnumCode Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />