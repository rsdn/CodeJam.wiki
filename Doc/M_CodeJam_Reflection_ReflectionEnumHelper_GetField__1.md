# ReflectionEnumHelper.GetField(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Searches for the public field with the specified enumeration value.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static FieldInfo GetField<T>(
	T value
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetField(Of T As {Structure, New}) ( 
	value As T
) As FieldInfo
```

**F#**<br />
``` F#
static member GetField : 
        value : 'T -> FieldInfo  when 'T : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />An enumeration value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a><br />An object representing the public field with the specified enumeration value, if found; otherwise, null.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionEnumHelper">ReflectionEnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />