# CompetitionLimitProviderBase Class
 

Base class for metrics providers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Limits.CompetitionLimitProviderBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Limits_LogNormalLimitProvider">CodeJam.PerfTests.Running.Limits.LogNormalLimitProvider</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider">CodeJam.PerfTests.Running.Limits.PercentileLimitProvider</a><br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class CompetitionLimitProviderBase : ICompetitionLimitProvider
```

**VB**<br />
``` VB
Public MustInherit Class CompetitionLimitProviderBase
	Implements ICompetitionLimitProvider
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CompetitionLimitProviderBase =  
    class
        interface ICompetitionLimitProvider
    end
```

<br />
The CompetitionLimitProviderBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase__ctor">CompetitionLimitProviderBase</a></td><td>
Initializes a new instance of the CompetitionLimitProviderBase class</td></tr></table>&nbsp;
<a href="#competitionlimitproviderbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_ShortInfo">ShortInfo</a></td><td>
Short description for the provider.</td></tr></table>&nbsp;
<a href="#competitionlimitproviderbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetActualValues">TryGetActualValues</a></td><td>
Actual values for the benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetCompetitionLimit_1">TryGetCompetitionLimit(Benchmark, Summary)</a></td><td>
Limits for the benchmark.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetCompetitionLimit">TryGetCompetitionLimit(BenchmarkReport, BenchmarkReport, Boolean)</a></td><td>
Limits for the benchmark.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetReports">TryGetReports</a></td><td>
Reports for the benchmark and the baseline.</td></tr></table>&nbsp;
<a href="#competitionlimitproviderbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br /><a href="T_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider">CodeJam.PerfTests.Running.Limits.ICompetitionLimitProvider</a><br />