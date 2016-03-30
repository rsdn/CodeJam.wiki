# DisposableExtensions.DisposeAll Method (IEnumerable(IDisposable), Func(Exception, Boolean))
 _**\[This is preliminary documentation and is subject to change.\]**_

Invokes the dispose for each item in the *disposables*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void DisposeAll(
	[NotNullAttribute][InstantHandleAttribute] this IEnumerable<IDisposable> disposables,
	[NotNullAttribute][InstantHandleAttribute] Func<Exception, bool> exceptionHandler
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub DisposeAll ( 
	<NotNullAttribute><InstantHandleAttribute> disposables As IEnumerable(Of IDisposable),
	<NotNullAttribute><InstantHandleAttribute> exceptionHandler As Func(Of Exception, Boolean)
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member DisposeAll : 
        [<NotNullAttribute>][<InstantHandleAttribute>] disposables : IEnumerable<IDisposable> * 
        [<NotNullAttribute>][<InstantHandleAttribute>] exceptionHandler : Func<Exception, bool> -> unit 

```


#### Parameters
&nbsp;<dl><dt>disposables</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>)<br />The multiple <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instances.</dd><dt>exceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />The exception handler.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_DisposableExtensions">DisposableExtensions Class</a><br /><a href="Overload_CodeJam_DisposableExtensions_DisposeAll">DisposeAll Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />