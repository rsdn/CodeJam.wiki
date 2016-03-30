# EnumHelper.IsDefined(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an indication whether a constant with a specified value exists in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static bool IsDefined<T>(
	T value
)

```

**VB**<br />
``` VB
<PureAttribute>
Public Shared Function IsDefined(Of T) ( 
	value As T
) As Boolean
```

**F#**<br />
``` F#
[<PureAttribute>]
static member IsDefined : 
        value : 'T -> bool 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />The value or name of a constant in *T*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a constant in enumType has a value equal to value; otherwise, false.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />