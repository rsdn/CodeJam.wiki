# IRunnableBenchmark Interface
 

Base interface to manage the benchmark runs.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public interface IRunnableBenchmark
```

**VB**<br />
``` VB
Public Interface IRunnableBenchmark
```

**F#**<br />
``` F#
type IRunnableBenchmark =  interface end
```

The IRunnableBenchmark type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Init">Init</a></td><td>
Initializes the specified benchmark before the <a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Run">Run()</a> call.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Run">Run</a></td><td>
Runs the benchmark. The <a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Init">Init(Benchmark, TextWriter)</a> method should be called before calling this.</td></tr></table>&nbsp;
<a href="#irunnablebenchmark-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains Namespace</a><br />