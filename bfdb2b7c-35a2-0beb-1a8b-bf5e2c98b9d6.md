# StringExtension.ThrowIfNullOrWhiteSpace(*TException*) Method (String, String, String)
 

Throws if *value* is null or empty or whitespace.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.1+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfNullOrWhiteSpace<TException>(
	this string value,
	string parameter,
	string message
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.String<br />The value to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd><dt>message</dt><dd>Type: System.String<br />A message describing the error.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TException</dt><dd>The type of the exception to be thrown. Such an exception should have at least one constructor taking two strings as arguments, the first one for the *parameter* and the second one for the *message*.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type String. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>Exception</td><td>An exception of type *TException* is throw if *value* is null or empty or whitespace. Such an exception must have at least one public constructor with two strings.</td></tr></table>

## Remarks
This method throws an exception of type *TException* if value of *value* is null or empty or whitespace. The value of *parameter* is used as first constructor argument and the value of *message* is used as second constructor argument.

## See Also


#### Reference
<a href="95c440b6-5e06-f7fb-935b-929cba2c9d77">StringExtension Class</a><br /><a href="c4a4c007-9a02-8238-1609-48554a957fbd">ThrowIfNullOrWhiteSpace Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="ec1d74a8-9c8c-0c7e-9d71-b019ad991a6f">StringExtension.ThrowIfNullOrWhiteSpace(String)</a><br /><a href="6c4d190e-5225-91fc-af93-b4aceb785bf0">StringExtension.ThrowIfNullOrWhiteSpace(String, String)</a><br /><a href="5f76f4e1-1a85-85c4-4caa-3a7f6596cf45">StringExtension.ThrowIfNullOrWhiteSpace(String, String, String)</a><br /><a href="dda4582d-a162-cffc-ac6d-373cc9282761">StringExtension.ThrowIfNullOrWhiteSpace(TException)(String)</a><br /><a href="50c636a2-580a-2c68-94c9-a2520736fec9">StringExtension.ThrowIfNullOrWhiteSpace(TException)(String, String)</a><br />