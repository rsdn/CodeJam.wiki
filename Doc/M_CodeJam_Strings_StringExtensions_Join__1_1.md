# StringExtensions.Join(*T*) Method (IEnumerable(*T*), String)
 

Concatenates the members of a collection, using the specified separator between each member.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static string Join<T>(
	this IEnumerable<T> values,
	string separator
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Join(Of T) ( 
	values As IEnumerable(Of T),
	separator As String
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Join : 
        values : IEnumerable<'T> * 
        separator : string -> string 

```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />A collection that contains the strings to concatenate.</dd><dt>separator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to use as a separator. *separator* is included in the returned string only if *values* has more than one element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Strings.StringExtensions.Join``1(System.Collections.Generic.IEnumerable{``0},System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string that consists of the members of *values* delimited by the *separator* string. If *values* has no members, the method returns <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Strings_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_Strings_StringExtensions_Join">Join Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />