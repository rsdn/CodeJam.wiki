# LazyDictionary.Create(*TKey*, *TValue*) Method (Func(*TKey*, *TValue*), IEqualityComparer(*TKey*), LazyThreadSafetyMode)
 

Creates implementation of <a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ILazyDictionary<TKey, TValue> Create<TKey, TValue>(
	Func<TKey, TValue> valueFactory,
	IEqualityComparer<TKey> comparer,
	LazyThreadSafetyMode threadSafety
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of TKey, TValue) ( 
	valueFactory As Func(Of TKey, TValue),
	comparer As IEqualityComparer(Of TKey),
	threadSafety As LazyThreadSafetyMode
) As ILazyDictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
static member Create : 
        valueFactory : Func<'TKey, 'TValue> * 
        comparer : IEqualityComparer<'TKey> * 
        threadSafety : LazyThreadSafetyMode -> ILazyDictionary<'TKey, 'TValue> 

```


#### Parameters
&nbsp;<dl><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />Function to create value on demand.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />Key comparer.</dd><dt>threadSafety</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ee792576" target="_blank">System.Threading.LazyThreadSafetyMode</a><br />One of the enumeration values that specifies the thread safety mode.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Type of key</dd><dt>TValue</dt><dd>Type of value</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary</a>(*TKey*, *TValue*)<br /><a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a> implementation.

## See Also


#### Reference
<a href="T_CodeJam_Collections_LazyDictionary">LazyDictionary Class</a><br /><a href="Overload_CodeJam_Collections_LazyDictionary_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />