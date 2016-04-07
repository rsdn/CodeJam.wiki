# ServiceProviderHelper Class
 _**\[This is preliminary documentation and is subject to change.\]**_

<a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a> and <a href="T_CodeJam_Services_IServicePublisher">IServicePublisher</a> helper methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Services.ServiceProviderHelper<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class ServiceProviderHelper
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ServiceProviderHelper
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type ServiceProviderHelper =  class end
```

The ServiceProviderHelper type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetRequiredService">GetRequiredService(IServiceProvider, Type)</a></td><td>
Gets the service object of the specified type, or throws an exception if service not registered.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetRequiredService__1">GetRequiredService(T)(IServiceProvider)</a></td><td>
Gets the service object of the specified type, or throws an exception if service not registered.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetService__1">GetService(T)</a></td><td>
Gets the service object of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_Publish__1">Publish(T)(IServicePublisher, Func(IServicePublisher, T))</a></td><td>
Publish service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_Publish__1_1">Publish(T)(IServicePublisher, T)</a></td><td>
Publish service.</td></tr></table>&nbsp;
<a href="#serviceproviderhelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />