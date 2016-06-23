# ReflectionExtensions.GetItemType Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a value indicating whether the current <i>Type</i> encompasses or refers to another type; that is, whether the provided Type is an array, a pointer, or is passed by reference.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Type GetItemType(
	this Type type
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetItemType ( 
	type As Type
) As Type
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetItemType : 
        type : Type -> Type 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to get item type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br />Returns item type or null.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />