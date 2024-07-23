# Create New Field

If you would like to create your own field type follow these steps:
1. Create notation attribute, inherited from `InputDataBaseAttribute` class. You can change behavior with `DefaultPreview` and `ValueBuilder` methods.
2. Create custom field type (inherited from `InputPartBase` class) or use existing one to be able to map notation properly.
3. Add a custom map rule to the form's mapper (`InputForm<T>.Mapper`)

# Examples

## Integer field

### Create notation attribute

As shown in the example below you should inherit you attribute from `InputDataBaseAttribute`. You can enrich your attribute facilities with custom properties.

In the example the `min` and `max` values are being provided. They are used to preview input number and check provided constraints.

The `ValueBuilder` method converts the input object/string to an int type (via parsing) and returns it 

```C#
public class IntInputAttribute(string caption, string description, int min = int.MinValue, int max = int.MaxValue, bool isNecessary = true, string? previewMethodName = null) : TextInputAttribute(caption, description, isNecessary, previewMethodName)
{
    public int MinValue { get; set; } = min;

    public int MaxValue { get; set; } = max;

    // Preview input value; return error message or null if valid
    public override LocalSet? DefaultPreview(object? input)
    {
        var error = base.DefaultPreview(input);
        if (error is null)
        {
            var str = (string)input;
            if (!int.TryParse(str, out int value))
                return Locals.ShouldTypeNumberErrorKey;
            else if (value < MinValue || value > MaxValue)
                return new(Locals.NumberBetweenErrorKey, [ MinValue, MaxValue ]);
            else if (value < MinValue)
                return new(Locals.NumberGreaterThanErrorKey, [ MinValue ]);
            else if (value > MaxValue)
                return new(Locals.NumberLessThanErrorKey, [ MaxValue ]);
            return null;
        }
        else return error;
    }

    // Convert input value to a target type
    public override object? ValueBuilder(object? input)
    {
        if (input is string str)
        {
            if (int.TryParse(str, out int value))
                return value;
        }
        return base.ValueBuilder(input);
        // base ValueBuilder(object? input) => input;
    }
}
```

### Custom field type

For this example no special field is realized. User input collected with simple `StringInputPart`.

### Provide custom map rule

Each `InputForm<T>` can be overloaded with a custom mapper. If not provided, the global mapper is used.

```C#
public InputForm(T formData, FieldMapper? mapper = null)
{
    FormData = formData ?? throw new ArgumentNullException(nameof(formData));
    InputParts = [];

    Initialize(mapper ?? FieldMapper.GlobalMapper);
}
```

If you would like to update map rules globally - for each creating form - override the global mapper.

```C#
FieldMapper.GlobalMapper.DeclareInputField(typeof(IntInputAttribute), StringInputPart.BuildSelf, override: true);
```

If you would like to update map rules locally - only for a one certain form - create new map, declare rules and pass it via constructor.

```C#
var customMapper = new FieldMapper();
customMapper.DeclareInputField(typeof(IntInputAttribute), StringInputPart.BuildSelf, override: true);
```

# Notes

1. The default input field for a mapper is a `StringInputPart`. It is resolved automatically if a custom field is not provided.

Declarations, mentioned above, are redundant.

2. Each created `FieldMapper` has preset map rules:

`BoolDataAttribute` -> `BoolInputPart`

`TextInputAttribute` -> `StringInputPart`

`IntInputAttribute` -> `StringInputPart`

`SelectDataAttribute` -> `BrowseInputPart`

`BrowseDataAttribute` -> `SelectInputPart`