# ServiceContainer.GetService Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the service object of the specified type.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object GetService(
	Type serviceType
)
```

**VB**<br />
``` VB
Public Function GetService ( 
	serviceType As Type
) As Object
```

**F#**<br />
``` F#
abstract GetService : 
        serviceType : Type -> Object 
override GetService : 
        serviceType : Type -> Object 
```


#### Parameters
&nbsp;<dl><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />An object that specifies the type of service object to get.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />A service object of type *serviceType*.-or- null if there is no service object of type *serviceType*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/wacy2d1s" target="_blank">IServiceProvider.GetService(Type)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceContainer">ServiceContainer Class</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />