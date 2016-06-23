# EnumHelper.IsDefined(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the specified value is defined

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsDefined<TEnum>(
	TEnum value
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function IsDefined(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	value As TEnum
) As Boolean
```

**F#**<br />
``` F#
static member IsDefined : 
        value : 'TEnum -> bool  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The value to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if enum defines the value.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />