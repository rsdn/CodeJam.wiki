# PercentileLimitProvider Class
 

Percentile-based competition limit provider.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase">CodeJam.PerfTests.Running.Limits.CompetitionLimitProviderBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.Running.Limits.PercentileLimitProvider<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class PercentileLimitProvider : CompetitionLimitProviderBase
```

**VB**<br />
``` VB
Public Class PercentileLimitProvider
	Inherits CompetitionLimitProviderBase
```

**F#**<br />
``` F#
type PercentileLimitProvider =  
    class
        inherit CompetitionLimitProviderBase
    end
```

<br />
The PercentileLimitProvider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider__ctor">PercentileLimitProvider</a></td><td>
Initializes a new instance of the PercentileLimitProvider class.</td></tr></table>&nbsp;
<a href="#percentilelimitprovider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_LimitModeDelta">LimitModeDelta</a></td><td>
Delta to loose percentiles by. Used for <a href="M_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider_TryGetCompetitionLimit">TryGetCompetitionLimit(Benchmark, Summary)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_MaxRatioPercentile">MaxRatioPercentile</a></td><td>
Percentile for the maximum timing ratio.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_MinRatioPercentile">MinRatioPercentile</a></td><td>
Percentile for the minimum timing ratio.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_ShortInfo">ShortInfo</a></td><td>
Short description for the provider.
 (Overrides <a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_ShortInfo">CompetitionLimitProviderBase.ShortInfo</a>.)</td></tr></table>&nbsp;
<a href="#percentilelimitprovider-class">Back to Top</a>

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
Actual values for the benchmark.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase">CompetitionLimitProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetCompetitionLimit_1">TryGetCompetitionLimit(Benchmark, Summary)</a></td><td>
Limits for the benchmark.
 (Inherited from <a href="T_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase">CompetitionLimitProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_TryGetCompetitionLimit">TryGetCompetitionLimit(BenchmarkReport, BenchmarkReport, Boolean)</a></td><td>
Limits for the benchmark.
 (Overrides <a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimitProviderBase_TryGetCompetitionLimit">CompetitionLimitProviderBase.TryGetCompetitionLimit(BenchmarkReport, BenchmarkReport, Boolean)</a>.)</td></tr></table>&nbsp;
<a href="#percentilelimitprovider-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Limits_PercentileLimitProvider_P20To80">P20To80</a></td><td>
Metric is based on 20 (lower boundary) and 80 (upper boundary) percentiles.</td></tr></table>&nbsp;
<a href="#percentilelimitprovider-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br /><a href="T_CodeJam_PerfTests_Running_Limits_ICompetitionLimitProvider">CodeJam.PerfTests.Running.Limits.ICompetitionLimitProvider</a><br />