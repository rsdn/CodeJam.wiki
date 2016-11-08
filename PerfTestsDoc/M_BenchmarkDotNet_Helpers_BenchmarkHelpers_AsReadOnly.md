# BenchmarkHelpers.AsReadOnly Method 
 

Creates read-only wrapper for the config.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IConfig AsReadOnly(
	this IConfig config
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AsReadOnly ( 
	config As IConfig
) As IConfig
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AsReadOnly : 
        config : IConfig -> IConfig 

```


#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: IConfig<br />The config to wrap.</dd></dl>

#### Return Value
Type: IConfig<br />Read-only wrapper for the config.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type IConfig. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />