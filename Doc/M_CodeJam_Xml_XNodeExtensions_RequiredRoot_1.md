# XNodeExtensions.RequiredRoot Method (XDocument, XName)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns *document* root, or throws an exception, if root is null or has another name.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static XElement RequiredRoot(
	[NotNullAttribute] this XDocument document,
	[NotNullAttribute] XName rootName
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function RequiredRoot ( 
	<NotNullAttribute> document As XDocument,
	<NotNullAttribute> rootName As XName
) As XElement
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member RequiredRoot : 
        [<NotNullAttribute>] document : XDocument * 
        [<NotNullAttribute>] rootName : XName -> XElement 

```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />\[Missing <param name="document"/> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredRoot(System.Xml.Linq.XDocument,System.Xml.Linq.XName)"\]</dd><dt>rootName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />\[Missing <param name="rootName"/> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredRoot(System.Xml.Linq.XDocument,System.Xml.Linq.XName)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a><br />\[Missing <returns> documentation for "M:CodeJam.Xml.XNodeExtensions.RequiredRoot(System.Xml.Linq.XDocument,System.Xml.Linq.XName)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="Overload_CodeJam_Xml_XNodeExtensions_RequiredRoot">RequiredRoot Overload</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />