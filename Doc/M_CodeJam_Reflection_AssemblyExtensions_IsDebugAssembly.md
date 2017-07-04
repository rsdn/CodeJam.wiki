# AssemblyExtensions.IsDebugAssembly Method 
 

Checks that the assembly is build with <a href="http://msdn2.microsoft.com/en-us/library/aycefcte" target="_blank">IsJITOptimizerDisabled</a> set to `false`.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsDebugAssembly(
	this Assembly assembly
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsDebugAssembly ( 
	assembly As Assembly
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsDebugAssembly : 
        assembly : Assembly -> bool 

```


#### Parameters
&nbsp;<dl><dt>assembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The assembly to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the assembly was build with optimizations disabled.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_AssemblyExtensions">AssemblyExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />