# EnumerableExtensions.Split(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Splits the input sequence into a sequence of chunks of the specified size.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IEnumerable<T[]> Split<T>(
	[NotNullAttribute] this IEnumerable<T> source,
	int size
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function Split(Of T) ( 
	<NotNullAttribute> source As IEnumerable(Of T),
	size As Integer
) As IEnumerable(Of T())
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member Split : 
        [<NotNullAttribute>] source : IEnumerable<'T> * 
        size : int -> IEnumerable<'T[]> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The sequence to split into chunks.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size of the chunks.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*[])<br />A sequence of chunks of the specified size.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />