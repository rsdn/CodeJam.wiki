# ConcurrentRunBehavior Enumeration
 

Behavior for concurrent competition runs.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public enum ConcurrentRunBehavior
```

**VB**<br />
``` VB
Public Enumeration ConcurrentRunBehavior
```

**F#**<br />
``` F#
type ConcurrentRunBehavior
```

<br />

## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:CodeJam.PerfTests.Running.Core.ConcurrentRunBehavior.Lock">**Lock**</td><td>0</td><td>Use global (cross-process) lock to prevent concurrent runs.</td></tr><tr><td /><td target="F:CodeJam.PerfTests.Running.Core.ConcurrentRunBehavior.Skip">**Skip**</td><td>1</td><td>Competition will be skipped.</td></tr><tr><td /><td target="F:CodeJam.PerfTests.Running.Core.ConcurrentRunBehavior.Default">**Default**</td><td>0</td><td>Same as Lock: use global (cross-process) lock to prevent concurrent runs.</td></tr></table>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />