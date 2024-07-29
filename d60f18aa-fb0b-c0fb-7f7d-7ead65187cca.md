# SingleExtension.ThrowIfOutOfRange Method (Single, Single, Single, String, String)
 

Throws if *value* is less than *minimum* or greater than *maximum*.

**Namespace:**&nbsp;<a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Exceptions (in Plexdata.Utilities.Exceptions.dll) Version: 1.0.0+df9d13ef6f9b7216ba6ccad2ee128ae397ac8625

## Syntax

**C#**<br />
``` C#
public static void ThrowIfOutOfRange(
	this float value,
	float minimum,
	float maximum,
	string parameter,
	string message
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: System.Single<br />The value to be checked.</dd><dt>minimum</dt><dd>Type: System.Single<br />The lower limit to be checked.</dd><dt>maximum</dt><dd>Type: System.Single<br />The upper limit to be checked.</dd><dt>parameter</dt><dd>Type: System.String<br />The parameter name that caused the exception.</dd><dt>message</dt><dd>Type: System.String<br />A message describing the error.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Single. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentOutOfRangeException</td><td>This exception is throw if *value* is less than *minimum* or greater than *maximum*.</td></tr></table>

## Remarks

This method throws an ArgumentOutOfRangeException(String, String) if value of *value* is less than value of *minimum* or greater than value of *maximum*. The value of *parameter* is used as parameter name and the value of *message* is used as message.

Attention, there is no check whether *minimum* is really less than or equal to *maximum*! It is the caller’s responsibility to ensure this.


## See Also


#### Reference
<a href="e18cf621-b00f-0f11-a207-eb874914a418">SingleExtension Class</a><br /><a href="1bdaba61-2970-4324-05b0-8f7513bbfc6b">ThrowIfOutOfRange Overload</a><br /><a href="7261a9b0-73d8-fb3a-1199-f4a7b3031c68">Plexdata.Utilities.Exceptions.Extensions Namespace</a><br /><a href="8b3eac21-d9dd-80f0-30cb-d6f9532f0365">SingleExtension.ThrowIfOutOfRange(Single, Single, Single)</a><br /><a href="3004fd76-76ac-5e73-54ed-14f59492c259">SingleExtension.ThrowIfOutOfRange(Single, Single, Single, String)</a><br /><a href="71265cf6-8d83-00b5-0162-5bcd076be158">SingleExtension.ThrowIfOutOfRange(TException)(Single, Single, Single)</a><br /><a href="2479e4ed-d21a-8cf5-264e-1179eda60616">SingleExtension.ThrowIfOutOfRange(TException)(Single, Single, Single, String)</a><br /><a href="6be2a2e3-f342-b91d-410b-918be28cd86c">SingleExtension.ThrowIfOutOfRange(TException)(Single, Single, Single, String, String)</a><br />