# LazyDictionary.Create(*TKey*, *TValue*) Method (Func(*TKey*, *TValue*), IEqualityComparer(*TKey*), Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates implementation of <a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static ILazyDictionary<TKey, TValue> Create<TKey, TValue>(
	[NotNullAttribute] Func<TKey, TValue> valueFactory,
	[NotNullAttribute] IEqualityComparer<TKey> comparer,
	bool threadSafe
)

```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function Create(Of TKey, TValue) ( 
	<NotNullAttribute> valueFactory As Func(Of TKey, TValue),
	<NotNullAttribute> comparer As IEqualityComparer(Of TKey),
	threadSafe As Boolean
) As ILazyDictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member Create : 
        [<NotNullAttribute>] valueFactory : Func<'TKey, 'TValue> * 
        [<NotNullAttribute>] comparer : IEqualityComparer<'TKey> * 
        threadSafe : bool -> ILazyDictionary<'TKey, 'TValue> 

```


#### Parameters
&nbsp;<dl><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />Function to create value on demand.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />Key comparer.</dd><dt>threadSafe</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, creates a thread safe impementation</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Type of key</dd><dt>TValue</dt><dd>Type of value</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary</a>(*TKey*, *TValue*)<br /><a href="T_CodeJam_Collections_ILazyDictionary_2">ILazyDictionary(TKey, TValue)</a> implementation.

## See Also


#### Reference
<a href="T_CodeJam_Collections_LazyDictionary">LazyDictionary Class</a><br /><a href="Overload_CodeJam_Collections_LazyDictionary_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />