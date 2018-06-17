# EnumHelper.GetDescription(*TEnum*) Method 
 

Returns description of enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static string GetDescription<TEnum>(
	TEnum value
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetDescription(Of TEnum As {Structure, New}) ( 
	value As TEnum
) As String
```

**F#**<br />
``` F#
static member GetDescription : 
        value : 'TEnum -> string  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />Enum value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>Enum type</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:CodeJam.EnumHelper.GetDescription``1(``0)"\]

## Remarks
Returns description of enum value specified by <a href="http://msdn2.microsoft.com/en-us/library/dd411771" target="_blank">DisplayAttribute</a>, or `null` if no attribute specified.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />