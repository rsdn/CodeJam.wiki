# StringExtensions.Join Method (IEnumerable(String), String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Concatenates the members of a constructed <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> collection of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, using the specified separator between each member.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string Join(
	this IEnumerable<string> values,
	string separator
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Join ( 
	values As IEnumerable(Of String),
	separator As String
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Join : 
        values : IEnumerable<string> * 
        separator : string -> string 

```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A collection that contains the strings to concatenate.</dd><dt>separator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to use as a separator. *separator* is included in the returned string only if *values* has more than one element.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string that consists of the members of *values* delimited by the *separator* string. If *values* has no members, the method returns <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Infix form of <a href="http://msdn2.microsoft.com/en-us/library/dd783876" target="_blank">Join(String, IEnumerable(String))</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_Join">Join Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />