# ServiceContainer Class
 

Service container.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Services.ServiceContainer<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam.Blocks (in CodeJam.Blocks.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class ServiceContainer : IServicePublisher, 
	IServiceProvider, IDisposable
```

**VB**<br />
``` VB
Public Class ServiceContainer
	Implements IServicePublisher, IServiceProvider, IDisposable
```

**F#**<br />
``` F#
type ServiceContainer =  
    class
        interface IServicePublisher
        interface IServiceProvider
        interface IDisposable
    end
```

The ServiceContainer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer__ctor">ServiceContainer(Boolean)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer__ctor_1">ServiceContainer(IServiceProvider, Boolean)</a></td><td>
Initializes a new instance of the <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> class.</td></tr></table>&nbsp;
<a href="#servicecontainer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer_Dispose">Dispose</a></td><td>
Calls <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> methods in all created service instances, that implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer_GetService">GetService</a></td><td>
Gets the service object of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer_Publish">Publish(Type, Func(IServicePublisher, Object))</a></td><td>
Publish service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Services_ServiceContainer_Publish_1">Publish(Type, Object)</a></td><td>
Publish service.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#servicecontainer-class">Back to Top</a>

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
<a href="#servicecontainer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />