# ServiceProviderHelper.GetRequiredService Method (IServiceProvider, Type)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the service object of the specified type, or throws an exception if service not registered.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Object GetRequiredService(
	this IServiceProvider provider,
	Type serviceType
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetRequiredService ( 
	provider As IServiceProvider,
	serviceType As Type
) As Object
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetRequiredService : 
        provider : IServiceProvider * 
        serviceType : Type -> Object 

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">System.IServiceProvider</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a>.</dd><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />An object that specifies the type of service object to get.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />A service object of type *serviceType*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper Class</a><br /><a href="Overload_CodeJam_Services_ServiceProviderHelper_GetRequiredService">GetRequiredService Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />