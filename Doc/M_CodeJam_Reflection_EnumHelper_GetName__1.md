# EnumHelper.GetName(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves the name of the constant in the specified enumeration that has the specified value.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[CanBeNullAttribute]
[PureAttribute]
public static string GetName<T>(
	T value
)

```

**VB**<br />
``` VB
<CanBeNullAttribute>
<PureAttribute>
Public Shared Function GetName(Of T) ( 
	value As T
) As String
```

**F#**<br />
``` F#
[<CanBeNullAttribute>]
[<PureAttribute>]
static member GetName : 
        value : 'T -> string 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />The value of a particular enumerated constant in terms of its underlying type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string containing the name of the enumerated constant in enumType whose value is value; or null if no such constant is found.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />