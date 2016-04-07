# ServiceProviderHelper.GetRequiredService(*T*) Method (IServiceProvider)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the service object of the specified type, or throws an exception if service not registered.

**Namespace:**&nbsp;<a href="N_CodeJam_Services">CodeJam.Services</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetRequiredService<T>(
	this IServiceProvider provider
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetRequiredService(Of T) ( 
	provider As IServiceProvider
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetRequiredService : 
        provider : IServiceProvider -> 'T 

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">System.IServiceProvider</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>An object that specifies the type of service object to get.</dd></dl>

#### Return Value
Type: *T*<br />A service object of type *T*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/zbywf1tw" target="_blank">IServiceProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Services_ServiceProviderHelper">ServiceProviderHelper Class</a><br /><a href="Overload_CodeJam_Services_ServiceProviderHelper_GetRequiredService">GetRequiredService Overload</a><br /><a href="N_CodeJam_Services">CodeJam.Services Namespace</a><br />