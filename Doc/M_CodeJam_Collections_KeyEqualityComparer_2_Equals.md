# KeyEqualityComparer(*T*, *TKey*).Equals Method (*T*, *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the specified objects are equal.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Equals(
	T x,
	T y
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	x As T,
	y As T
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        x : 'T * 
        y : 'T -> bool 
override Equals : 
        x : 'T * 
        y : 'T -> bool 
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="T_CodeJam_Collections_KeyEqualityComparer_2">*T*</a><br />The first object of type *T* to compare.</dd><dt>y</dt><dd>Type: <a href="T_CodeJam_Collections_KeyEqualityComparer_2">*T*</a><br />The second object of type *T* to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified objects are equal; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132154" target="_blank">IEqualityComparer(T).Equals(T, T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey) Class</a><br /><a href="Overload_CodeJam_Collections_KeyEqualityComparer_2_Equals">Equals Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />