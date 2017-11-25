List of available attributes
* [Binding](#Binding)
* [Value](#Value)
* [Field](#Field)
* [SelectFrom](#SelectFrom)

# Field
### Introduction
The field attribute is used to set custom field options, for example the name:
```cs
[Field(Name = "Custom name value")]
```
or even more like Icons and Tooltips!
```cs
[Field(Name = "First Name", Tooltip = "Enter your first name here.", Icon = PackIconKind.Account)]
```

# Binding
### Introduction
The binding attribute is used to set custom binding options, for example:

```cs
[Binding(StringFormat = "c", ConverterCulture = "pt-BR")]
```

# SelectFrom
### Introduction
The SelectFrom attribute is used to bind to a control that contains multiple options (Comboboxes and RadioButtons), for example:

```cs
[SelectFrom(new[] { "I don't know", "Because I wanted to" }, SelectionType = SelectionType.ComboBox)]
public string Reason { get; set; }
```

# Value
### Introduction
Value attributes are used to set validation rules like this

```cs
[Value(Must.NotBeEmpty)]
```

you can use any of the "Must" enumerable members and pass arguments like this

```cs
[Value(Must.BeGreaterThan, 0)]
```

and even set a custom validation error message

```cs
[Value(Must.BeGreaterThan, 0, Message = "Value can't be 0 because I said so")]
```