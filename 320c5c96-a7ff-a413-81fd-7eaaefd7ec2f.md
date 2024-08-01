# UInt32Extension.ThrowIfLessThan Method (UInt32, UInt32, String)
 

Throws if *value* is less than *minimum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfLessThan(
	this uint value,
	uint minimum,
	string parameter
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.UInt32<br />The value to be checked.</dd><dt>minimum</dt><dd>Type: System.UInt32<br />The lower limit to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type UInt32. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentOutOfRangeException</td><td>This exception is throw if *value* is less than *minimum*.</td></tr></table>

## Remarks
This method throws an ArgumentOutOfRangeException(String) if value of *value* is less than value of *minimum*. The value of *parameter* is used as parameter name.

## See Also


#### Reference
<a href="adab3855-42d6-b27b-65d8-3d65601635ca">UInt32Extension Class</a><br /><a href="0b714a04-485a-6fdc-d17d-c20484faea16">ThrowIfLessThan Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="5a59582f-1f35-5c68-df31-aeb2275a5b98">UInt32Extension.ThrowIfLessThan(UInt32, UInt32)</a><br /><a href="898c7078-7b31-25e0-2777-9901e5e5f60a">UInt32Extension.ThrowIfLessThan(UInt32, UInt32, String, String)</a><br /><a href="55dbc4dd-fd58-16ab-2b2d-f3bbad93de2c">UInt32Extension.ThrowIfLessThan(TException)(UInt32, UInt32)</a><br /><a href="bda5847a-559c-93f2-1756-9bb48ce40a5d">UInt32Extension.ThrowIfLessThan(TException)(UInt32, UInt32, String)</a><br /><a href="b062dd26-1d74-b03f-4e13-ef5698514543">UInt32Extension.ThrowIfLessThan(TException)(UInt32, UInt32, String, String)</a><br />