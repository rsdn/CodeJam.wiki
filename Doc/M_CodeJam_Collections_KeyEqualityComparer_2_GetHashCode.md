# KeyEqualityComparer(*T*, *TKey*).GetHashCode Method (*T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a hash code for the specified object.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int GetHashCode(
	T obj
)
```

**VB**<br />
``` VB
Public Function GetHashCode ( 
	obj As T
) As Integer
```

**F#**<br />
``` F#
abstract GetHashCode : 
        obj : 'T -> int 
override GetHashCode : 
        obj : 'T -> int 
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_CodeJam_Collections_KeyEqualityComparer_2">*T*</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> for which a hash code is to be returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A hash code for the specified object.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132155" target="_blank">IEqualityComparer(T).GetHashCode(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Collections_KeyEqualityComparer_2">KeyEqualityComparer(T, TKey) Class</a><br /><a href="Overload_CodeJam_Collections_KeyEqualityComparer_2_GetHashCode">GetHashCode Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />