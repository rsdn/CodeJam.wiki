# CompetitionLimit Class
 

Class that describes limits for benchmarks participating in competition.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Limits.CompetitionLimit<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class CompetitionLimit
```

**VB**<br />
``` VB
Public Class CompetitionLimit
```

**F#**<br />
``` F#
type CompetitionLimit =  class end
```

<br />
The CompetitionLimit type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit__ctor">CompetitionLimit</a></td><td>
Initializes a new instance of the CompetitionLimit class.</td></tr></table>&nbsp;
<a href="#competitionlimit-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreAll">IgnoreAll</a></td><td>
All limits are ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreMaxRatio">IgnoreMaxRatio</a></td><td>
The maximum timing ratio limit is ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreMinRatio">IgnoreMinRatio</a></td><td>
The minimum timing ratio limit is ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsEmpty">IsEmpty</a></td><td>
All limits are empty.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MaxRatio">MaxRatio</a></td><td>
The maximum timing ratio relative to the baseline.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MaxRatioRounded">MaxRatioRounded</a></td><td>
The maximum timing ratio (rounded, two digits).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MaxRatioText">MaxRatioText</a></td><td>
The string representation of maximum timing ratio limit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MinRatio">MinRatio</a></td><td>
The minimum timing ratio relative to the baseline.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MinRatioRounded">MinRatioRounded</a></td><td>
The minimum timing ratio (rounded, two digits).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Limits_CompetitionLimit_MinRatioText">MinRatioText</a></td><td>
The string representation of minimum timing ratio limit.</td></tr></table>&nbsp;
<a href="#competitionlimit-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_CheckLimitsFor">CheckLimitsFor</a></td><td>
Checks if actual values fits into limits represented by this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMaxLimitOk">IsMaxLimitOk</a></td><td>
Helper method for checking the value against max limit.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMinLimitOk">IsMinLimitOk</a></td><td>
Helper method for checking the value against min limit.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_ShouldBeUpdatedMax">ShouldBeUpdatedMax</a></td><td>
Helper method for checking before extending the max limit. IMPORTANT: DO NOT replace with call to <a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMaxLimitOk">IsMaxLimitOk(Double, Double)</a>. Implementation may change in the future.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_ShouldBeUpdatedMin">ShouldBeUpdatedMin</a></td><td>
Helper method for checking before extending the min limit. IMPORTANT: DO NOT replace with call to <a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IsMinLimitOk">IsMinLimitOk(Double, Double)</a>. Implementation may change in the future.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Limits_CompetitionLimit_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#competitionlimit-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Empty">Empty</a></td><td>
The empty competition limit.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_EmptyValue">EmptyValue</a></td><td>
Empty value for the competition limit.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Ignored">Ignored</a></td><td>
The ignored (will not be checked) competition limit.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreValue">IgnoreValue</a></td><td>
Ignored value for the competition limit..</td></tr></table>&nbsp;
<a href="#competitionlimit-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Limits">CodeJam.PerfTests.Running.Limits Namespace</a><br />