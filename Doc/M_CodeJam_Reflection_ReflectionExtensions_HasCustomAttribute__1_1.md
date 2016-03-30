# ReflectionExtensions.HasCustomAttribute(*T*) Method (ICustomAttributeProvider, Func(*T*, Boolean), Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns true if at least one attribute of type *T* specified in *member* corresponds to *predicate*.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static bool HasCustomAttribute<T>(
	[NotNullAttribute] this ICustomAttributeProvider member,
	[NotNullAttribute] Func<T, bool> predicate,
	bool inherit = false
)
where T : Attribute

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function HasCustomAttribute(Of T As Attribute) ( 
	<NotNullAttribute> member As ICustomAttributeProvider,
	<NotNullAttribute> predicate As Func(Of T, Boolean),
	Optional inherit As Boolean = false
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member HasCustomAttribute : 
        [<NotNullAttribute>] member : ICustomAttributeProvider * 
        [<NotNullAttribute>] predicate : Func<'T, bool> * 
        ?inherit : bool 
(* Defaults:
        let _inherit = defaultArg inherit false
*)
-> bool  when 'T : Attribute

```


#### Parameters
&nbsp;<dl><dt>member</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">System.Reflection.ICustomAttributeProvider</a><br />Member, on which custom attributes is looking for.</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A function to test each attribute for a condition</dd><dt>inherit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />When true, look up the hierarchy chain for the inherited custom attributes.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the custom attribute.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.Reflection.ReflectionExtensions.HasCustomAttribute``1(System.Reflection.ICustomAttributeProvider,System.Func{``0,System.Boolean},System.Boolean)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">ICustomAttributeProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="Overload_CodeJam_Reflection_ReflectionExtensions_HasCustomAttribute">HasCustomAttribute Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />