# ReflectionExtensions.CreateInstance Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates instance of *type* with specified *parameters*.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Object CreateInstance(
	this Type type,
	params ParamInfo[] parameters
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CreateInstance ( 
	type As Type,
	ParamArray parameters As ParamInfo()
) As Object
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member CreateInstance : 
        type : Type * 
        parameters : ParamInfo[] -> Object 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type to create instance.</dd><dt>parameters</dt><dd>Type: <a href="T_CodeJam_Reflection_ParamInfo">CodeJam.Reflection.ParamInfo</a>[]<br />Constructor parameters</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />Instance of type

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*type* is null</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>No suitable constructors found</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />