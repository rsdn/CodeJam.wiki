# EnumerableExtensions.ToStrings(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns string representations of *source* items.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IEnumerable<string> ToStrings<T>(
	[NotNullAttribute] this IEnumerable<T> source
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function ToStrings(Of T) ( 
	<NotNullAttribute> source As IEnumerable(Of T)
) As IEnumerable(Of String)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member ToStrings : 
        [<NotNullAttribute>] source : IEnumerable<'T> -> IEnumerable<string> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />\[Missing <param name="source"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.ToStrings``1(System.Collections.Generic.IEnumerable{``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />\[Missing <returns> documentation for "M:CodeJam.Collections.EnumerableExtensions.ToStrings``1(System.Collections.Generic.IEnumerable{``0})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />