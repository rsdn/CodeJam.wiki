# ReflectionExtensions.GetMemberType Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the type of this member.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Type GetMemberType(
	this MemberInfo memberInfo
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetMemberType ( 
	memberInfo As MemberInfo
) As Type
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetMemberType : 
        memberInfo : MemberInfo -> Type 

```


#### Parameters
&nbsp;<dl><dt>memberInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">System.Reflection.MemberInfo</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br />If the member is a property, returns <a href="http://msdn2.microsoft.com/en-us/library/3893z9ey" target="_blank">PropertyType</a>.If the member is a field, returns <a href="http://msdn2.microsoft.com/en-us/library/s7ew9af7" target="_blank">FieldType</a>.If the member is a method, returns <a href="http://msdn2.microsoft.com/en-us/library/7s14s9kb" target="_blank">ReturnType</a>.If the member is a constructor, returns <a href="http://msdn2.microsoft.com/en-us/library/0x9d77ht" target="_blank">DeclaringType</a>.If the member is an event, returns <a href="http://msdn2.microsoft.com/en-us/library/h5dc8x3z" target="_blank">EventHandlerType</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />