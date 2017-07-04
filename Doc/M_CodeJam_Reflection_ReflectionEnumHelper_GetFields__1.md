# ReflectionEnumHelper.GetFields(*TEnum*) Method 
 

Returns enum fields for enum type.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static FieldInfo[] GetFields<TEnum>()
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetFields(Of TEnum As {Structure, New}) As FieldInfo()
```

**F#**<br />
``` F#
static member GetFields : unit -> FieldInfo[]  when 'TEnum : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>[]<br />List of enum fields.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionEnumHelper">ReflectionEnumHelper Class</a><br /><a href="Overload_CodeJam_Reflection_ReflectionEnumHelper_GetFields">GetFields Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />