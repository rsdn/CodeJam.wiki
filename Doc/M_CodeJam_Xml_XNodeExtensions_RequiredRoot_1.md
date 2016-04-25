# XNodeExtensions.RequiredRoot Method (XDocument, XName)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns *document* root, or throws an exception, if root is null or has another name.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static XElement RequiredRoot(
	this XDocument document,
	XName rootName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RequiredRoot ( 
	document As XDocument,
	rootName As XName
) As XElement
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RequiredRoot : 
        document : XDocument * 
        rootName : XName -> XElement 

```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />The document.</dd><dt>rootName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />Name of the root tag</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a><br />Document root

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*document* is null</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/k6s18s52" target="_blank">XmlException</a></td><td>Document has no root with specified name.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="Overload_CodeJam_Xml_XNodeExtensions_RequiredRoot">RequiredRoot Overload</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />