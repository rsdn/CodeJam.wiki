# RangeBoundaryFrom(*T*).CompareTo Method (RangeBoundaryFrom(*T*))
 

Compares the current boundary with another one. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	RangeBoundaryFrom<T> other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As RangeBoundaryFrom(Of T)
) As Integer
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : RangeBoundaryFrom<'T> -> int 
override CompareTo : 
        other : RangeBoundaryFrom<'T> -> int 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>)<br />Boundary to compare with this.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A value that indicates the relative order of the objects being compared. The return value has the following meanings: * Less than zero This object is less than the *other* parameter. * Zero This object is equal to *other*. * Greater than zero This object is greater than *other*.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo">CompareTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />