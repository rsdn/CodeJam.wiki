# NUnitCompetitionRunner.GetOutputDirectory Method 
 

Returns output directory that should be used for running the test.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests.NUnit (in CodeJam.PerfTests.NUnit.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected override string GetOutputDirectory(
	Assembly targetAssembly
)
```

**VB**<br />
``` VB
Protected Overrides Function GetOutputDirectory ( 
	targetAssembly As Assembly
) As String
```

**F#**<br />
``` F#
abstract GetOutputDirectory : 
        targetAssembly : Assembly -> string 
override GetOutputDirectory : 
        targetAssembly : Assembly -> string 
```

<br />

#### Parameters
&nbsp;<dl><dt>targetAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The target assembly tests will be run for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Output directory that should be used for running the test or `null` if the current directory should be used.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_NUnitCompetitionRunner">NUnitCompetitionRunner Class</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />