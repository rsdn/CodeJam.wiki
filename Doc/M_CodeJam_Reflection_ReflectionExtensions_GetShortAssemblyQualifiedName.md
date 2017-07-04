# ReflectionExtensions.GetShortAssemblyQualifiedName Method 
 

Gets the short form of assembly qualified type name (without assembly version or assembly key).

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static string GetShortAssemblyQualifiedName(
	this Type type
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetShortAssemblyQualifiedName ( 
	type As Type
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetShortAssemblyQualifiedName : 
        type : Type -> string 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type to get the name for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The short form of assembly qualified type name.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples

```
// result is "CodeJam.Reflection.ReflectionExtensions, CodeJam";
var shortNameWithAssembly = typeof(ReflectionExtensions).GetShortAssemblyQualifiedName();
```


## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />