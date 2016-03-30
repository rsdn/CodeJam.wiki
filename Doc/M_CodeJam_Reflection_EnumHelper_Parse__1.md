# EnumHelper.Parse(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts the string representation of the name or numeric *value* of one or more enumerated constants to an equivalent enumerated object. A parameter *ignoreCase* specifies whether the operation is case-insensitive.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static T Parse<T>(
	[NotNullAttribute] string value,
	bool ignoreCase = true
)

```

**VB**<br />
``` VB
<PureAttribute>
Public Shared Function Parse(Of T) ( 
	<NotNullAttribute> value As String,
	Optional ignoreCase As Boolean = true
) As T
```

**F#**<br />
``` F#
[<PureAttribute>]
static member Parse : 
        [<NotNullAttribute>] value : string * 
        ?ignoreCase : bool 
(* Defaults:
        let _ignoreCase = defaultArg ignoreCase true
*)
-> 'T 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing the name or value to convert.</dd><dt>ignoreCase (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to ignore case; false to regard case.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An enumeration type.</dd></dl>

#### Return Value
Type: *T*<br />An object of type enumType whose value is represented by value.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />