# KeyEqualityComparer.Create(*T*, *TKey*) Method (Func(*T*, *TKey*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a .

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public static KeyEqualityComparer<T, TKey> Create<T, TKey>(
	[NotNullAttribute] Func<T, TKey> keySelector,
	[CanBeNullAttribute] IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<NotNullAttribute>
Public Shared Function Create(Of T, TKey) ( 
	<NotNullAttribute> keySelector As Func(Of T, TKey),
	<CanBeNullAttribute> comparer As IEqualityComparer(Of TKey)
) As KeyEqualityComparer(Of T, TKey)
```

**F#**<br />
``` F#
[<NotNullAttribute>]
static member Create : 
        [<NotNullAttribute>] keySelector : Func<'T, 'TKey> * 
        [<CanBeNullAttribute>] comparer : IEqualityComparer<'TKey> -> KeyEqualityComparer<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TKey*)<br />The function to extract the key for each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The equality comparer to use to compare the keys.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the comparing elements.</dd><dt>TKey</dt><dd>The type of the key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer</a>(*T*, *TKey*)<br />A .

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer">KeyEqualityComparer Class</a><br /><a href="Overload_CodeJam_Collections_KeyEqualityComparer_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br /><a href="T_CodeJam_Collections_KeyEqualityComparer_2">CodeJam.Collections.KeyEqualityComparer(T, TKey)</a><br /><a href="T_CodeJam_Collections_KeyEqualityComparer_2">CodeJam.Collections.KeyEqualityComparer(T, TKey)</a><br />