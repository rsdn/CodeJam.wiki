# Range(*T*, *TKey*).Clamp Method 
 

Ensures that the value fits into a range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public T Clamp(
	T value
)
```

**VB**<br />
``` VB
Public Function Clamp ( 
	value As T
) As T
```

**F#**<br />
``` F#
member Clamp : 
        value : 'T -> 'T 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">*T*</a><br />The value to be adjusted.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">*T*</a><br />A new value that fits into a range specified

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The range is empty or any of its boundaries is exclusive.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />