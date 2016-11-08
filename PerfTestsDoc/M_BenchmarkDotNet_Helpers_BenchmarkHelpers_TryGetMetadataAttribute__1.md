# BenchmarkHelpers.TryGetMetadataAttribute(*TAttribute*) Method 
 

Performs search for metadata attribute in the following order: * type attributes * container type attributes (if the *type* is nested type) * assembly attributes.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TAttribute TryGetMetadataAttribute<TAttribute>(
	this Type type
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TryGetMetadataAttribute(Of TAttribute) ( 
	type As Type
) As TAttribute
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TryGetMetadataAttribute : 
        type : Type -> 'TAttribute 

```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type the attribute is searched for.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TAttribute</dt><dd>Type of the attribute to search for.</dd></dl>

#### Return Value
Type: *TAttribute*<br />Metadata attribute for the type.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />