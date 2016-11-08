# InProcessValidator.Validate Method 
 

Proofs that benchmarks' jobs match the environment.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Validators">BenchmarkDotNet.Validators</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ValidationError> Validate(
	IList<Benchmark> benchmarks
)
```

**VB**<br />
``` VB
Public Function Validate ( 
	benchmarks As IList(Of Benchmark)
) As IEnumerable(Of ValidationError)
```

**F#**<br />
``` F#
abstract Validate : 
        benchmarks : IList<Benchmark> -> IEnumerable<ValidationError> 
override Validate : 
        benchmarks : IList<Benchmark> -> IEnumerable<ValidationError> 
```


#### Parameters
&nbsp;<dl><dt>benchmarks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(Benchmark)<br />The benchmarks to validate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(ValidationError)<br />Enumerable of validation errors.

#### Implements
IValidator.Validate(IList(Benchmark))<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Validators_InProcessValidator">InProcessValidator Class</a><br /><a href="N_BenchmarkDotNet_Validators">BenchmarkDotNet.Validators Namespace</a><br />