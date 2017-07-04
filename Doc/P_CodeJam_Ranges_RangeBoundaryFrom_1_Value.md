# RangeBoundaryFrom(*T*).Value Property 
 

The value of the boundary.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public T Value { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Value As T
	Get
```

**F#**<br />
``` F#
member Value : 'T with get

```


#### Property Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a><br />The value of the boundary of  if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> equals to `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Thrown if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> equals to `false`.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">System.InvalidOperationException</a><br />