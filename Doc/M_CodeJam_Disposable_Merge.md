# Disposable.Merge Method (IEnumerable(IDisposable))
 _**\[This is preliminary documentation and is subject to change.\]**_

Combine multiple <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instances into single one.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IDisposable Merge(
	[NotNullAttribute] this IEnumerable<IDisposable> disposables
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function Merge ( 
	<NotNullAttribute> disposables As IEnumerable(Of IDisposable)
) As IDisposable
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member Merge : 
        [<NotNullAttribute>] disposables : IEnumerable<IDisposable> -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>disposables</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>)<br />\[Missing <param name="disposables"/> documentation for "M:CodeJam.Disposable.Merge(System.Collections.Generic.IEnumerable{System.IDisposable})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />\[Missing <returns> documentation for "M:CodeJam.Disposable.Merge(System.Collections.Generic.IEnumerable{System.IDisposable})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Disposable">Disposable Class</a><br /><a href="Overload_CodeJam_Disposable_Merge">Merge Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />