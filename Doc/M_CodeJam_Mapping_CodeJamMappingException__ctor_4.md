# CodeJamMappingException Constructor (String, Exception)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the <a href="T_CodeJam_Mapping_CodeJamMappingException">CodeJamMappingException</a> class with the specified error message and InnerException property.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public CodeJamMappingException(
	string message,
	Exception innerException
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String,
	innerException As Exception
)
```

**F#**<br />
``` F#
new : 
        message : string * 
        innerException : Exception -> CodeJamMappingException
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to display to the client when the exception is thrown.</dd><dt>innerException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The InnerException, if any, that threw the current exception.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Mapping_CodeJamMappingException">CodeJamMappingException Class</a><br /><a href="Overload_CodeJam_Mapping_CodeJamMappingException__ctor">CodeJamMappingException Overload</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Exception.Message</a><br /><a href="http://msdn2.microsoft.com/en-us/library/902sca80" target="_blank">Exception.InnerException</a><br />