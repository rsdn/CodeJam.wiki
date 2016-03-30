# ConcurrentLazyDictionary(*TKey*, *TValue*) Constructor (Func(*TKey*, *TValue*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initialize instance.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ConcurrentLazyDictionary(
	[NotNullAttribute] Func<TKey, TValue> valueFactory,
	IEqualityComparer<TKey> comparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	<NotNullAttribute> valueFactory As Func(Of TKey, TValue),
	comparer As IEqualityComparer(Of TKey)
)
```

**F#**<br />
``` F#
new : 
        [<NotNullAttribute>] valueFactory : Func<'TKey, 'TValue> * 
        comparer : IEqualityComparer<'TKey> -> ConcurrentLazyDictionary
```


#### Parameters
&nbsp;<dl><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">*TKey*</a>, <a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">*TValue*</a>)<br />Function to create value on demand.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">*TKey*</a>)<br />Key comparer.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Threading_ConcurrentLazyDictionary_2">ConcurrentLazyDictionary(TKey, TValue) Class</a><br /><a href="Overload_CodeJam_Threading_ConcurrentLazyDictionary_2__ctor">ConcurrentLazyDictionary(TKey, TValue) Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />