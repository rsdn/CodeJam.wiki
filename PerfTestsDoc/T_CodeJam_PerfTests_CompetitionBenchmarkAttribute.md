# CompetitionBenchmarkAttribute Class
 

Attribute for competition benchmark.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">System.Attribute</a><br />&nbsp;&nbsp;&nbsp;&nbsp;BenchmarkAttribute<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.PerfTests.CompetitionBenchmarkAttribute<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests">CodeJam.PerfTests</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class CompetitionBenchmarkAttribute : BenchmarkAttribute
```

**VB**<br />
``` VB
Public Class CompetitionBenchmarkAttribute
	Inherits BenchmarkAttribute
```

**F#**<br />
``` F#
type CompetitionBenchmarkAttribute =  
    class
        inherit BenchmarkAttribute
    end
```

<br />
The CompetitionBenchmarkAttribute type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_CompetitionBenchmarkAttribute__ctor">CompetitionBenchmarkAttribute()</a></td><td>
Constructor for competition benchmark attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_CompetitionBenchmarkAttribute__ctor_1">CompetitionBenchmarkAttribute(Double)</a></td><td>
Marks the competition benchmark.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_CompetitionBenchmarkAttribute__ctor_2">CompetitionBenchmarkAttribute(Double, Double)</a></td><td>
Marks the competition benchmark.</td></tr></table>&nbsp;
<a href="#competitionbenchmarkattribute-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Baseline</td><td> (Inherited from BenchmarkAttribute.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Description</td><td> (Inherited from BenchmarkAttribute.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_CompetitionBenchmarkAttribute_DoesNotCompete">DoesNotCompete</a></td><td>
Exclude the benchmark from competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_CompetitionBenchmarkAttribute_MaxRatio">MaxRatio</a></td><td>
The maximum timing ratio relative to the baseline. Set to <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Empty">Empty</a> (used by default) to mark the limit as unset but updateable during the annotation. Set to <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreValue">IgnoreValue</a> to ignore the limit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_CompetitionBenchmarkAttribute_MinRatio">MinRatio</a></td><td>
The minimum timing ratio relative to the baseline. Set to <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_Empty">Empty</a> (used by default) to mark the limit as unset but updateable during the annotation. Set to <a href="F_CodeJam_PerfTests_Running_Limits_CompetitionLimit_IgnoreValue">IgnoreValue</a> to ignore the limit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>OperationsPerInvoke</td><td> (Inherited from BenchmarkAttribute.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sa1bf03e" target="_blank">TypeId</a></td><td>
When implemented in a derived class, gets a unique identifier for this <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr></table>&nbsp;
<a href="#competitionbenchmarkattribute-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/09ds241w" target="_blank">Equals</a></td><td>
Returns a value that indicates whether this instance is equal to a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/365e1bxs" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tbkb5x6t" target="_blank">IsDefaultAttribute</a></td><td>
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy7chz44" target="_blank">Match</a></td><td>
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#competitionbenchmarkattribute-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests">CodeJam.PerfTests Namespace</a><br />BenchmarkAttribute<br />