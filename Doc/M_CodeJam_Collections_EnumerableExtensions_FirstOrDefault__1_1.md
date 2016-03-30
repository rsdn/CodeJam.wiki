# EnumerableExtensions.FirstOrDefault(*T*) Method (IEnumerable(*T*), *T*, Func(*T*, Boolean))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns first element, or specified *defaultValue*, if sequence is empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static T FirstOrDefault<T>(
	[NotNullAttribute][InstantHandleAttribute] this IEnumerable<T> source,
	T defaultValue,
	[NotNullAttribute][InstantHandleAttribute] Func<T, bool> predicate
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function FirstOrDefault(Of T) ( 
	<NotNullAttribute><InstantHandleAttribute> source As IEnumerable(Of T),
	defaultValue As T,
	<NotNullAttribute><InstantHandleAttribute> predicate As Func(Of T, Boolean)
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member FirstOrDefault : 
        [<NotNullAttribute>][<InstantHandleAttribute>] source : IEnumerable<'T> * 
        defaultValue : 'T * 
        [<NotNullAttribute>][<InstantHandleAttribute>] predicate : Func<'T, bool> -> 'T 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />\[Missing <param name="source"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.FirstOrDefault``1(System.Collections.Generic.IEnumerable{``0},``0,System.Func{``0,System.Boolean})"\]</dd><dt>defaultValue</dt><dd>Type: *T*<br />\[Missing <param name="defaultValue"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.FirstOrDefault``1(System.Collections.Generic.IEnumerable{``0},``0,System.Func{``0,System.Boolean})"\]</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />\[Missing <param name="predicate"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.FirstOrDefault``1(System.Collections.Generic.IEnumerable{``0},``0,System.Func{``0,System.Boolean})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:CodeJam.Collections.EnumerableExtensions.FirstOrDefault``1(System.Collections.Generic.IEnumerable{``0},``0,System.Func{``0,System.Boolean})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_FirstOrDefault">FirstOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />