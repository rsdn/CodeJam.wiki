# Memory.Compare Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the first count of bytes of the *p1* is equal to the *p2*.

**Namespace:**&nbsp;<a href="N_CodeJam_Utilities">CodeJam.Utilities</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool Compare(
	byte* p1,
	byte* p2,
	int count
)
```

**VB**<br />
``` VB

```

**F#**<br />
``` F#

```


#### Parameters
&nbsp;<dl><dt>p1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />The first buffer to compare.</dd><dt>p2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />The second buffer to compare.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if all count bytes of the *p1* and *p2* are equal; otherwise, false.

## See Also


#### Reference
<a href="T_CodeJam_Utilities_Memory">Memory Class</a><br /><a href="N_CodeJam_Utilities">CodeJam.Utilities Namespace</a><br />