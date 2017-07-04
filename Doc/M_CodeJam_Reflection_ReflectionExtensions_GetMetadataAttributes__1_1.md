# ReflectionExtensions.GetMetadataAttributes(*TAttribute*) Method (ICustomAttributeProvider, Boolean)
 

Performs search for metadata attributes. If the *thisLevelOnly* is `true`, the search is performed in the following order: * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TAttribute> GetMetadataAttributes<TAttribute>(
	this ICustomAttributeProvider attributeProvider,
	bool thisLevelOnly
)
where TAttribute : class

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMetadataAttributes(Of TAttribute As Class) ( 
	attributeProvider As ICustomAttributeProvider,
	thisLevelOnly As Boolean
) As IEnumerable(Of TAttribute)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetMetadataAttributes : 
        attributeProvider : ICustomAttributeProvider * 
        thisLevelOnly : bool -> IEnumerable<'TAttribute>  when 'TAttribute : not struct

```


#### Parameters
&nbsp;<dl><dt>attributeProvider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">System.Reflection.ICustomAttributeProvider</a><br />Metadata attribute source.</dd><dt>thisLevelOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Do not check containers for the attributes.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TAttribute</dt><dd>Type of the attribute or type of the interface implemented by the attributes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TAttribute*)<br />Metadata attributes.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a95ec8ey" target="_blank">ICustomAttributeProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Search logic for each level matches to the <a href="http://msdn2.microsoft.com/en-us/library/ms130871" target="_blank">GetCustomAttributes(MemberInfo, Type, Boolean)</a> method (inherit = `true`). including checks of <a href="http://msdn2.microsoft.com/en-us/library/4kc2f9bs" target="_blank">AttributeUsageAttribute</a>. Ordering of attributes at each level is undefined and depends on runtime implementation.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="Overload_CodeJam_Reflection_ReflectionExtensions_GetMetadataAttributes">GetMetadataAttributes Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />