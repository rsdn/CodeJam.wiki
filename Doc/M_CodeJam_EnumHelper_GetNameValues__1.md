# EnumHelper.GetNameValues(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a dictionary containing the enum names and their values.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IReadOnlyDictionary<string, TEnum> GetNameValues<TEnum>(
	bool ignoreCase = false
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function GetNameValues(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	Optional ignoreCase As Boolean = false
) As IReadOnlyDictionary(Of String, TEnum)
```

**F#**<br />
``` F#
static member GetNameValues : 
        ?ignoreCase : bool 
(* Defaults:
        let _ignoreCase = defaultArg ignoreCase false
*)
-> IReadOnlyDictionary<string, 'TEnum>  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>ignoreCase (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the case of the name will be ignored.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">IReadOnlyDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, *TEnum*)<br />Returns a dictionary containing the enum names and their values.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />