# EnumerableExtensions.AsList(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Casts the specified sequence to <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> if possible, or creates a <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> from.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static List<T> AsList<T>(
	[NotNullAttribute][InstantHandleAttribute] this IEnumerable<T> source
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function AsList(Of T) ( 
	<NotNullAttribute><InstantHandleAttribute> source As IEnumerable(Of T)
) As List(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member AsList : 
        [<NotNullAttribute>][<InstantHandleAttribute>] source : IEnumerable<'T> -> List<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to create a <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> from.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of source.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> that contains elements from the input sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />