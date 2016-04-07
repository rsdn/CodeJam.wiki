# ServiceProviderHelper.Publish(*T*) Method (IServicePublisher, Func(IServicePublisher, *T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Publish service.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IDisposable Publish<T>(
	this IServicePublisher publisher,
	Func<IServicePublisher, T> instanceFactory
)
where T : class

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Publish(Of T As Class) ( 
	publisher As IServicePublisher,
	instanceFactory As Func(Of IServicePublisher, T)
) As IDisposable
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Publish : 
        publisher : IServicePublisher * 
        instanceFactory : Func<IServicePublisher, 'T> -> IDisposable  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>publisher</dt><dd>Type: <a href="T_CodeJam_Services_IServicePublisher">CodeJam.Services.IServicePublisher</a><br />Service publisher.</dd><dt>instanceFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Services_IServicePublisher">IServicePublisher</a>, *T*)<br />Factory to create service instance</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of service object to publish.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Disposable cookie to conceal published service

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Services_IServicePublisher">IServicePublisher</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper Class</a><br /><a href="Overload_CodeJam_Services_ServiceProviderHelper_Publish">Publish Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />