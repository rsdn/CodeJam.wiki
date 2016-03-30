# ReflectionExtensions.GetCustomAttributes(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an array of custom attributes defined on this *member*, identified by type *T*, or empty array if there are no custom attribute of that type.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static T[] GetCustomAttributes<T>(
	[NotNullAttribute] this ICustomAttributeProvider member,
	bool inherit = false
)
where T : Attribute

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function GetCustomAttributes(Of T As Attribute) ( 
	<NotNullAttribute> member As ICustomAttributeProvider,
	Optional inherit As Boolean = false
) As T()
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member GetCustomAttributes : 
        [<NotNullAttribute>] member : ICustomAttributeProvider * 
        ?inherit : bool 
(* Defaults:
        let _inherit = defaultArg inherit false
*)
-> 'T[]  when 'T : Attribute

```


#### Parameters
&nbsp;<dl><dt>member</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">System.Reflection.ICustomAttributeProvider</a><br />Member, on which custom attributes is looking for.</dd><dt>inherit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When true, look up the hierarchy chain for the inherited custom attributes.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the custom attributes.</dd></dl>

#### Return Value
Type: *T*[]<br />An array of custom attributes, or empty array.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">ICustomAttributeProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />