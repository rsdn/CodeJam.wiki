# EnumHelper.GetField(*TEnum*) Method 
 

Gets field info of enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static FieldInfo GetField<TEnum>(
	TEnum value
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetField(Of TEnum As {Structure, New}) ( 
	value As TEnum
) As FieldInfo
```

**F#**<br />
``` F#
static member GetField : 
        value : 'TEnum -> FieldInfo  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The enum value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a><br /><a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a> corresponding to *value*.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />