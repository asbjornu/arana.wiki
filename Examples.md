## Follow a link

The following example;

1. Selects the `a` element with `@class="first"` inside the `ul` element with `@id="menu"`
2. Follows it to the referenced URI (defined in the `a@href` attribute).
3. Asserts that the title on the referenced page is equal to "Expected title".

```c#
// Create an Araña engine for a given web application
AranaEngine engine = new AranaEngine("http://example.com/");

// Select the anchor from the menu and follow it
engine.Select("ul#menu a.first").Follow();

// Assert that the expected title is correct on the resulting page
Assert.AreEqual("Expected title", engine.Select("title").InnerText);
```

## Post a form

The following example;
  
1. Selects the `form` element with `@id="aspnetForm"`
2. Submits the `form`;
  1. Without following redirect (indicated by the `false` argument to the `Submit()` method)
  2. With the form elements named `username` and `password` set to the values specified in the given `NameValueCollection`.
3. Asserts that the location being redirected to is equal to "/success".

```c#
// Create an Araña engine for a given web application
AranaEngine engine = new AranaEngine("http://example.com/");

// Select the form and submit it without following redirect and with the given values.
engine.Select("form#aspnetForm").Submit(false, new NameValueCollection
{
  {"username", "Administrator"},
  {"password", "2fmckX32a"},
});

// Assert that the location being redirected to is what we expect
Assert.AreEqual("/success", engine.Response.Location);
```

The point of a `Preselection` is that you don't need to know the `@name` of the form controls beforehand, but can instead select them with CSS selectors. Depending on the input type selected, values are set differently:

- `input[type=text]` and `textarea` has their value set with `input.Value("value")`
- `input[type=radio]` and `input[type=checkbox]` are checked with `input.Check()`
- `select` has a given `option` selected with `select.Choose(1)` where the argument is the zero-based index of the option you'd like to select.

## Post a form with authentication

The following example:

1. Creates an `AranaEngine` with the HTTP basic credentials `Administrator` / `2fmckX32a`.
2. Selects the `form` element with `@id="aspnetForm"`.
3. Submits the `form` (following any redirection that might happen automatically).
4. Asserts that the base of the HTTP status code of the resulting page is 200.
5. Asserts that the `@value` of the `input` with `@id="user-name"` is equal to `Administrator`.

```c#
// Create an Araña engine for a given web application and authenticate with
// the username "Administrator" and password "2fmckX32a".
AranaEngine engine = new AranaEngine("http://example.com/",
                                     NetworkCredential("Administrator", "2fmckX32a"));

// Select the form and submit it with no values.
engine.Select("form#aspnetForm").Submit();

// Assert that the resulting page returns an expected HTTP status code.
Assert.AreEqual(200, engine.Response.StatusBase,
                "The HTTP status code returned was not the expected '200'.");

// Assert that the resulting page contains an input field with the
// expected value 'Administrator'.
Assert.AreEqual("Administrator", engine.Select("input#name").Value(),
                "The input#name field's value is incorrect.");
```