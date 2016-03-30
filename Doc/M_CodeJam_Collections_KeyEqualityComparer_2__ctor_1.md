# KeyEqualityComparer(*T*, *TKey*) Constructor (Func(*T*, *TKey*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public KeyEqualityComparer(
	[NotNullAttribute] Func<T, TKey> keySelector,
	IEqualityComparer<TKey> comparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	<NotNullAttribute> keySelector As Func(Of T, TKey),
	comparer As IEqualityComparer(Of TKey)
)
```

**F#**<br />
``` F#
new : 
        [<NotNullAttribute>] keySelector : Func<'T, 'TKey> * 
        comparer : IEqualityComparer<'TKey> -> KeyEqualityComparer
```


#### Parameters
&nbsp;<dl><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Collections_KeyEqualityComparer_2">*T*</a>, <a href="T_CodeJam_Collections_KeyEqualityComparer_2">*TKey*</a>)<br />The function to extract the key for each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="T_CodeJam_Collections_KeyEqualityComparer_2">*TKey*</a>)<br />The equality comparer to use to compare the keys.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey) Class</a><br /><a href="Overload_CodeJam_Collections_KeyEqualityComparer_2__ctor">KeyEqualityComparer(T, TKey) Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />