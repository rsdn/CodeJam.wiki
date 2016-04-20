# NaturalOrderStringComparer.Compare Method (String, String, Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.

**Namespace:**&nbsp;<a href="N_CodeJam_Strings">CodeJam.Strings</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static int Compare(
	string a,
	string b,
	bool ignoreCase
)
```

**VB**<br />
``` VB
Public Shared Function Compare ( 
	a As String,
	b As String,
	ignoreCase As Boolean
) As Integer
```

**F#**<br />
``` F#
static member Compare : 
        a : string * 
        b : string * 
        ignoreCase : bool -> int 

```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The first object to compare.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The second object to compare.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to ignore case during the comparison; otherwise, false.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed integer that indicates the relative values of *a* and *b*, as shown in the following table. Value Meaning Less than zero *a* is less than *b*. Zero *a* equals *b*. Greater than zero *a* is greater than *b*.

## See Also


#### Reference
<a href="T_CodeJam_Strings_NaturalOrderStringComparer">NaturalOrderStringComparer Class</a><br /><a href="Overload_CodeJam_Strings_NaturalOrderStringComparer_Compare">Compare Overload</a><br /><a href="N_CodeJam_Strings">CodeJam.Strings Namespace</a><br />