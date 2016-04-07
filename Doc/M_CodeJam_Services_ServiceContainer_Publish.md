# ServiceContainer.Publish Method (Type, Func(IServicePublisher, Object))
 _**\[This is preliminary documentation and is subject to change.\]**_

Publish service.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IDisposable Publish(
	Type serviceType,
	Func<IServicePublisher, Object> instanceFactory
)
```

**VB**<br />
``` VB
Public Function Publish ( 
	serviceType As Type,
	instanceFactory As Func(Of IServicePublisher, Object)
) As IDisposable
```

**F#**<br />
``` F#
abstract Publish : 
        serviceType : Type * 
        instanceFactory : Func<IServicePublisher, Object> -> IDisposable 
override Publish : 
        serviceType : Type * 
        instanceFactory : Func<IServicePublisher, Object> -> IDisposable 
```


#### Parameters
&nbsp;<dl><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of service object to publish.</dd><dt>instanceFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Services_IServicePublisher">IServicePublisher</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />Factory to create service instance</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Disposable cookie to conceal published service

#### Implements
<a href="M_CodeJam_Services_IServicePublisher_Publish">IServicePublisher.Publish(Type, Func(IServicePublisher, Object))</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceContainer">ServiceContainer Class</a><br /><a href="Overload_CodeJam_Services_ServiceContainer_Publish">Publish Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />