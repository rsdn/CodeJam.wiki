# NullableHelper.AsNullable(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns nullable of specified value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Nullable<T> AsNullable<T>(
	this T value
)
where T : struct, new()

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AsNullable(Of T As {Structure, New}) ( 
	value As T
) As Nullable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AsNullable : 
        value : 'T -> Nullable<'T>  when 'T : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />THe value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(*T*)<br />*value* wrapped in nullabe.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_NullableHelper">NullableHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />