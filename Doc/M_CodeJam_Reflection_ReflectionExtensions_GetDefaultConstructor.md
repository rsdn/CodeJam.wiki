# ReflectionExtensions.GetDefaultConstructor Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns default constructor.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ConstructorInfo GetDefaultConstructor(
	this Type type,
	bool exceptionIfNotExists = false
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetDefaultConstructor ( 
	type As Type,
	Optional exceptionIfNotExists As Boolean = false
) As ConstructorInfo
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetDefaultConstructor : 
        type : Type * 
        ?exceptionIfNotExists : bool 
(* Defaults:
        let _exceptionIfNotExists = defaultArg exceptionIfNotExists false
*)
-> ConstructorInfo 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> instance.</dd><dt>exceptionIfNotExists (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, throws an exception if type does not exists default constructor. Otherwise returns null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a><br />Returns <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a> or null.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />