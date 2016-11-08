# CompetitionFactDiscoverer.Discover Method 
 

Discover test cases from a test method.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core_Xunit">CodeJam.PerfTests.Running.Core.Xunit</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.xUnit (in CodeJam.PerfTests.xUnit.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IXunitTestCase> Discover(
	ITestFrameworkDiscoveryOptions discoveryOptions,
	ITestMethod testMethod,
	IAttributeInfo factAttribute
)
```

**VB**<br />
``` VB
Public Function Discover ( 
	discoveryOptions As ITestFrameworkDiscoveryOptions,
	testMethod As ITestMethod,
	factAttribute As IAttributeInfo
) As IEnumerable(Of IXunitTestCase)
```

**F#**<br />
``` F#
abstract Discover : 
        discoveryOptions : ITestFrameworkDiscoveryOptions * 
        testMethod : ITestMethod * 
        factAttribute : IAttributeInfo -> IEnumerable<IXunitTestCase> 
override Discover : 
        discoveryOptions : ITestFrameworkDiscoveryOptions * 
        testMethod : ITestMethod * 
        factAttribute : IAttributeInfo -> IEnumerable<IXunitTestCase> 
```

<br />

#### Parameters
&nbsp;<dl><dt>discoveryOptions</dt><dd>Type: ITestFrameworkDiscoveryOptions<br />The discovery options to be used.</dd><dt>testMethod</dt><dd>Type: ITestMethod<br />The test method the test cases belong to.</dd><dt>factAttribute</dt><dd>Type: IAttributeInfo<br />The fact attribute attached to the test method.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IXunitTestCase)<br />Returns zero or more test cases represented by the test method.

#### Implements
IXunitTestCaseDiscoverer.Discover(ITestFrameworkDiscoveryOptions, ITestMethod, IAttributeInfo)<br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_Xunit_CompetitionFactDiscoverer">CompetitionFactDiscoverer Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core_Xunit">CodeJam.PerfTests.Running.Core.Xunit Namespace</a><br />