# IServicePublisher.Publish Method (Type, Object)
 _**\[This is preliminary documentation and is subject to change.\]**_

Publish service.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
IDisposable Publish(
	Type serviceType,
	Object serviceInstance
)
```

**VB**<br />
``` VB
Function Publish ( 
	serviceType As Type,
	serviceInstance As Object
) As IDisposable
```

**F#**<br />
``` F#
abstract Publish : 
        serviceType : Type * 
        serviceInstance : Object -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of service object to publish.</dd><dt>serviceInstance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Instance of service of type *serviceType*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Disposable cookie to conceal published service

## See Also


#### Reference
<a href="T_CodeJam_Services_IServicePublisher">IServicePublisher Interface</a><br /><a href="Overload_CodeJam_Services_IServicePublisher_Publish">Publish Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />