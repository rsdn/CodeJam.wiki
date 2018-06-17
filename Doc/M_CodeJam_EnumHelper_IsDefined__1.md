# EnumHelper.IsDefined(*TEnum*) Method (String)
 

Determines whether the string representation of value is defined.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static bool IsDefined<TEnum>(
	string value
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function IsDefined(Of TEnum As {Structure, New}) ( 
	value As String
) As Boolean
```

**F#**<br />
``` F#
static member IsDefined : 
        value : string -> bool  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String representation of value to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if enum defines the value.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="Overload_CodeJam_EnumHelper_IsDefined">IsDefined Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />