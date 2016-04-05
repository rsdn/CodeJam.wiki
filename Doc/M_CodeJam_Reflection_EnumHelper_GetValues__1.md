# EnumHelper.GetValues(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves an array of the values of the constants in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T[] GetValues<T>()
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetValues(Of T As {Structure, New}) As T()
```

**F#**<br />
``` F#
static member GetValues : unit -> 'T[]  when 'T : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: *T*[]<br />An array that contains the values of the constants in enumType.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />