# CompetitionState Class
 

The class holding the state of the competition.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Running.Core.CompetitionState<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class CompetitionState
```

**VB**<br />
``` VB
Public Class CompetitionState
```

**F#**<br />
``` F#
type CompetitionState =  class end
```

<br />
The CompetitionState type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionState__ctor">CompetitionState</a></td><td>
Initializes a new instance of the CompetitionState class.</td></tr></table>&nbsp;
<a href="#competitionstate-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_Completed">Completed</a></td><td>
The competition was completed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_CompletedSuccessfully">CompletedSuccessfully</a></td><td>
The competition completed without warnings and errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_Config">Config</a></td><td>
The config for the competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_Elapsed">Elapsed</a></td><td>
Time elapsed since start of the competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_HasCriticalErrorsInRun">HasCriticalErrorsInRun</a></td><td>
There's a critical-severity messages for the current run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_HasTestErrorsInRun">HasTestErrorsInRun</a></td><td>
There's a error-severity messages for the current run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_HighestMessageSeverity">HighestMessageSeverity</a></td><td>
The highest message severity for entire competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_HighestMessageSeverityInRun">HighestMessageSeverityInRun</a></td><td>
The highest message severity for the run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_LastRunSummary">LastRunSummary</a></td><td>
The summary for the last completed run. Is null if the current run is not completed. Can be null if the run was completed with errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_Logger">Logger</a></td><td>
The logger for the competition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_LooksLikeLastRun">LooksLikeLastRun</a></td><td>
The competition has no additional runs requested or the count of runs is out of limit or there are critical errors in the run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Max limit for competition reruns.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_MessagesInRun">MessagesInRun</a></td><td>
Count of messages for the current run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_RunLimitExceeded">RunLimitExceeded</a></td><td>
The count of runs is out of limit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_RunNumber">RunNumber</a></td><td>
The number of the current run.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_RunsLeft">RunsLeft</a></td><td>
Expected count of runs left.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Running_Core_CompetitionState_SummaryFromAllRuns">SummaryFromAllRuns</a></td><td>
List of summaries from all runs.</td></tr></table>&nbsp;
<a href="#competitionstate-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionState_GetMessages">GetMessages</a></td><td>
Returns all messages for the competition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionState_RequestReruns">RequestReruns</a></td><td>
Request additional runs for the competition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionState_WriteMessage">WriteMessage(MessageSource, MessageSeverity, String)</a></td><td>
Adds a message for the competition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionState_WriteMessage_1">WriteMessage(MessageSource, MessageSeverity, String, Object[])</a></td><td>
Adds a message for the competition.</td></tr></table>&nbsp;
<a href="#competitionstate-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionCore_AddAnalyserWarning">AddAnalyserWarning</a></td><td>
Reports analyser warning.
 (Defined by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionCore">CompetitionCore</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_CodeJam_PerfTests_Running_Core_CompetitionCore_WriteExceptionMessage">WriteExceptionMessage</a></td><td>
Writes the setup exception message.
 (Defined by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionCore">CompetitionCore</a>.)</td></tr></table>&nbsp;
<a href="#competitionstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />