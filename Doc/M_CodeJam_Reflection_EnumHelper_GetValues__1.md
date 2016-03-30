# EnumHelper.GetValues(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves an array of the values of the constants in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static T[] GetValues<T>()

```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function GetValues(Of T) As T()
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member GetValues : unit -> 'T[] 

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: *T*[]<br />An array that contains the values of the constants in enumType.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />