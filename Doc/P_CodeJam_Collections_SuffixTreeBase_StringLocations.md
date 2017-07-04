# SuffixTreeBase.StringLocations Property 
 

List of locatons of added strings inside the InternalData

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
protected List<(int Start, int Length, , , T1 , T2 ,  ,  )> StringLocations { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property StringLocations As List(Of (Start As Integer, Length As Integer, , ,  As T1,  As T2,  As ,  As ))
	Get
```

**F#**<br />
``` F#
member StringLocations : List<ValueTuple<int, int>> with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/mt744804" target="_blank">ValueTuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

## See Also


#### Reference
<a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />