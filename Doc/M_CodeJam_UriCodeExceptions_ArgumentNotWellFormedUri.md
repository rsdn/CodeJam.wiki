# UriCodeExceptions.ArgumentNotWellFormedUri Method 
 

Creates  for invalid URI value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentException ArgumentNotWellFormedUri(
	string argumentName,
	string uri,
	UriKind uriKind
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentNotWellFormedUri ( 
	argumentName As String,
	uri As String,
	uriKind As UriKind
) As ArgumentException
```

**F#**<br />
``` F#
static member ArgumentNotWellFormedUri : 
        argumentName : string * 
        uri : string * 
        uriKind : UriKind -> ArgumentException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>uri</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The URI being checked.</dd><dt>uriKind</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms131586" target="_blank">System.UriKind</a><br />Expected kind of the URI.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />Initialized instance of .

## See Also


#### Reference
<a href="T_CodeJam_UriCodeExceptions">UriCodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br />