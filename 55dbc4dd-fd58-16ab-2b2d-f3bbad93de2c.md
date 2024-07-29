# UInt32Extension.ThrowIfLessThan(*TException*) Method (UInt32, UInt32)
 

Throws if *value* is less than *minimum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.0+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfLessThan<TException>(
	this uint value,
	uint minimum
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.UInt32<br />The value to be checked.</dd><dt>minimum</dt><dd>Type: System.UInt32<br />The lower limit to be checked.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TException</dt><dd>The type of the exception to be thrown. Such an exception should have at least a default constructor.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type UInt32. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>Exception</td><td>An exception of type *TException* is throw if *value* is less than *minimum*. Such an exception must have at least one public default constructor.</td></tr></table>

## Remarks
This method throws an exception of type *TException* if value of *value* is less than value of *minimum*.

## See Also


#### Reference
<a href="adab3855-42d6-b27b-65d8-3d65601635ca">UInt32Extension Class</a><br /><a href="0b714a04-485a-6fdc-d17d-c20484faea16">ThrowIfLessThan Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="5a59582f-1f35-5c68-df31-aeb2275a5b98">UInt32Extension.ThrowIfLessThan(UInt32, UInt32)</a><br /><a href="320c5c96-a7ff-a413-81fd-7eaaefd7ec2f">UInt32Extension.ThrowIfLessThan(UInt32, UInt32, String)</a><br /><a href="898c7078-7b31-25e0-2777-9901e5e5f60a">UInt32Extension.ThrowIfLessThan(UInt32, UInt32, String, String)</a><br /><a href="bda5847a-559c-93f2-1756-9bb48ce40a5d">UInt32Extension.ThrowIfLessThan(TException)(UInt32, UInt32, String)</a><br /><a href="b062dd26-1d74-b03f-4e13-ef5698514543">UInt32Extension.ThrowIfLessThan(TException)(UInt32, UInt32, String, String)</a><br />