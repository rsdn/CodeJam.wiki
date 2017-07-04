# Sequence.Random Method (Int32, Int32, Int32)
 

Creates infinite sequence of random int numbers;

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<int> Random(
	int minValue,
	int maxValue,
	int seed
)
```

**VB**<br />
``` VB
Public Shared Function Random ( 
	minValue As Integer,
	maxValue As Integer,
	seed As Integer
) As IEnumerable(Of Integer)
```

**F#**<br />
``` F#
static member Random : 
        minValue : int * 
        maxValue : int * 
        seed : int -> IEnumerable<int> 

```


#### Parameters
&nbsp;<dl><dt>minValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The inclusive lower bound of the random number returned.</dd><dt>maxValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The exclusive upper bound of the random number returned. maxValue must be greater than or equal to minValue.</dd><dt>seed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A number used to calculate a starting value for the pseudo-random number sequence. If a negative number is specified, the absolute value of the number is used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />Infinite random sequence.

## See Also


#### Reference
<a href="T_CodeJam_Collections_Sequence">Sequence Class</a><br /><a href="Overload_CodeJam_Collections_Sequence_Random">Random Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />