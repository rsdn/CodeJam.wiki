# BenchmarkHelpers.TotalNanoseconds Method 
 

Gets the value of the current TimeSpan structure expressed in nanoseconds.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static double TotalNanoseconds(
	this TimeSpan timeSpan
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TotalNanoseconds ( 
	timeSpan As TimeSpan
) As Double
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TotalNanoseconds : 
        timeSpan : TimeSpan -> float 

```


#### Parameters
&nbsp;<dl><dt>timeSpan</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />The timespan.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The total number of nanoseconds represented by this instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />