# EnumerableExtensions.FirstOrDefault(*T*) Method (IEnumerable(*T*), *T*, Func(*T*, Boolean))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the first element of the sequence that satisfies a condition or a specified *defaultValue* if no such element is found.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T FirstOrDefault<T>(
	this IEnumerable<T> source,
	T defaultValue,
	Func<T, bool> predicate
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FirstOrDefault(Of T) ( 
	source As IEnumerable(Of T),
	defaultValue As T,
	predicate As Func(Of T, Boolean)
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FirstOrDefault : 
        source : IEnumerable<'T> * 
        defaultValue : 'T * 
        predicate : Func<'T, bool> -> 'T 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to return an element from.</dd><dt>defaultValue</dt><dd>Type: *T*<br />Default value.</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A function to test each element for a condition.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of *source*.</dd></dl>

#### Return Value
Type: *T*<br />`default`(*T*) if *source* is empty or if no element passes the test specified by *predicate*; otherwise, the first element in source that passes the test specified by *predicate*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_FirstOrDefault">FirstOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />