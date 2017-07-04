# Range(*T*, *TKey*).ToValue Property 
 

The value of Boundary To.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public T ToValue { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ToValue As T
	Get
```

**F#**<br />
``` F#
member ToValue : 'T with get

```


#### Property Value
Type: <a href="T_CodeJam_Ranges_Range_2">*T*</a><br />The value of Boundary To or InvalidOperationException, if To.HasValue is `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Thrown if To.HasValue is `false`.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />