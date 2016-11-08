# AssemblyCompetitionConfig Properties
 

The <a href="T_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig">AssemblyCompetitionConfig</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowDebugBuilds">AllowDebugBuilds</a></td><td>
Allow debug builds to be used in competitions.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_AllowLongRunningBenchmarks">AllowLongRunningBenchmarks</a></td><td>
The analyser should not warn on benchmark runs that take longer than 0.5 sec to complete. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Competition limit provider.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ConcurrentRunBehavior">ConcurrentRunBehavior</a></td><td>
Behavior for concurrent competition runs.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_DetailedLogging">DetailedLogging</a></td><td>
Enable detailed logging.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_IgnoreExistingAnnotations">IgnoreExistingAnnotations</a></td><td>
The analyser should ignore existing limit annotations.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_KeepBenchmarkFiles">KeepBenchmarkFiles</a></td><td>
Determines if all auto-generated files should be kept or removed after running benchmarks.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a></td><td>
Log competition limits.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_MaxRunsAllowed">MaxRunsAllowed</a></td><td>
Total count of reruns allowed. Set this to zero to use default limit of 10 runs. (limit value can be overriden by <a href="T_CodeJam_PerfTests_Running_Core_CompetitionRunnerBase">CompetitionRunnerBase</a> implementation).
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_PreviousRunLogUri">PreviousRunLogUri</a></td><td>
URI of the log that contains competition limits from previous run(s). Relative paths, absolute paths and web URLs are supported. If <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a> set to `true`, the annotations will be updated with limits from the log. Set <a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_LogCompetitionLimits">LogCompetitionLimits</a>`true` to log the limits.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_ReportWarningsAsErrors">ReportWarningsAsErrors</a></td><td>
Report warnings as errors.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_RerunIfLimitsFailed">RerunIfLimitsFailed</a></td><td>
Rerun competition if competition limits check failed.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig_RunConfig">RunConfig</a></td><td>
Returns competition config for calling assembly.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BenchmarkDotNet_Configs_ReadOnlyConfig_UnionRule">UnionRule</a></td><td>
Get union rule.
 (Inherited from <a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig_UpdateSourceAnnotations">UpdateSourceAnnotations</a></td><td>
Try to update source annotations if competition limits check failed.
 (Inherited from <a href="T_CodeJam_PerfTests_Configs_ReadOnlyCompetitionConfig">ReadOnlyCompetitionConfig</a>.)</td></tr></table>&nbsp;
<a href="#assemblycompetitionconfig-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Configs_AssemblyCompetitionConfig">AssemblyCompetitionConfig Class</a><br /><a href="N_CodeJam_PerfTests_Configs">CodeJam.PerfTests.Configs Namespace</a><br />