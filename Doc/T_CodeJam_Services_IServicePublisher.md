# IServicePublisher Interface
 

Service publisher interface.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IServicePublisher : IServiceProvider
```

**VB**<br />
``` VB
Public Interface IServicePublisher
	Inherits IServiceProvider
```

**F#**<br />
``` F#
type IServicePublisher =  
    interface
        interface IServiceProvider
    end
```

The IServicePublisher type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wacy2d1s" target="_blank">GetService</a></td><td>
Gets the service object of the specified type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_IServicePublisher_Publish">Publish(Type, Func(IServicePublisher, Object))</a></td><td>
Publish service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_IServicePublisher_Publish_1">Publish(Type, Object)</a></td><td>
Publish service.</td></tr></table>&nbsp;
<a href="#iservicepublisher-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetRequiredService">GetRequiredService(Type)</a></td><td>Overloaded.  
Gets the service object of the specified type, or throws an exception if service not registered.
 (Defined by <a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetRequiredService__1">GetRequiredService(T)()</a></td><td>Overloaded.  
Gets the service object of the specified type, or throws an exception if service not registered.
 (Defined by <a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_GetService__1">GetService(T)</a></td><td>
Gets the service object of the specified type.
 (Defined by <a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_Publish__1_1">Publish(T)(T)</a></td><td>Overloaded.  
Publish service.
 (Defined by <a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_Services_ServiceProviderHelper_Publish__1">Publish(T)(Func(IServicePublisher, T))</a></td><td>Overloaded.  
Publish service.
 (Defined by <a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper</a>.)</td></tr></table>&nbsp;
<a href="#iservicepublisher-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />