# ReflectionExtensions.HasCustomAttribute Method (ICustomAttributeProvider, Type, Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns true if at least one attribute of type *attrType* specified in *member* exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static bool HasCustomAttribute(
	[NotNullAttribute] this ICustomAttributeProvider member,
	[NotNullAttribute] Type attrType,
	bool inherit = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function HasCustomAttribute ( 
	<NotNullAttribute> member As ICustomAttributeProvider,
	<NotNullAttribute> attrType As Type,
	Optional inherit As Boolean = false
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member HasCustomAttribute : 
        [<NotNullAttribute>] member : ICustomAttributeProvider * 
        [<NotNullAttribute>] attrType : Type * 
        ?inherit : bool 
(* Defaults:
        let _inherit = defaultArg inherit false
*)
-> bool 

```


#### Parameters
&nbsp;<dl><dt>member</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">System.Reflection.ICustomAttributeProvider</a><br />Member, on which custom attributes is looking for.</dd><dt>attrType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of the custom attribute.</dd><dt>inherit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When true, look up the hierarchy chain for the inherited custom attributes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.Reflection.ReflectionExtensions.HasCustomAttribute(System.Reflection.ICustomAttributeProvider,System.Type,System.Boolean)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">ICustomAttributeProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="Overload_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute">HasCustomAttribute Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />