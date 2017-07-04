# DebugEnumCode.AnyStateFlagUnset(*TEnum*) Method (*TEnum*, *TEnum*, String, Object[])
 

Asserts that any bit from specified state flag is not set.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void AnyStateFlagUnset<TEnum>(
	TEnum value,
	TEnum flags,
	string messageFormat,
	params Object[] args
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub AnyStateFlagUnset(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	value As TEnum,
	flags As TEnum,
	messageFormat As String,
	ParamArray args As Object()
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member AnyStateFlagUnset : 
        value : 'TEnum * 
        flags : 'TEnum * 
        messageFormat : string * 
        args : Object[] -> unit  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd><dt>flags</dt><dd>Type: *TEnum*<br />The bitwise combinations of the flags.</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum value.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugEnumCode">DebugEnumCode Class</a><br /><a href="Overload_CodeJam_DebugEnumCode_AnyStateFlagUnset">AnyStateFlagUnset Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />