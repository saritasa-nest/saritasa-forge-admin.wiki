## Contents

- [Fluent API](#fluent-api)
- [Data Attributes](#data-attributes)
- [Display Formatting](#display-formatting)
- [Data Sorting](#data-sorting)
- [Calculated Properties](#calculated-properties)
- [Display Properties as Title Case](#display-properties-as-title-case)
- [Default Values](#default-values)
- [Navigation Properties](#navigation-properties)
- [Exclude All Properties and Include Specific Only](#exclude-all-properties-and-include-specific-only)
- [Exclude Property from Query](#exclude-property-from-query)
- [Formatting Property as HTML](#formatting-property-as-html)
- [Generated Properties](#generated-properties)
- [Rich Text Field](#rich-text-field)
- [Image Properties](#image-properties)
    - [Configuration](#configuration)
    - [Max image size](#max-image-size)
- [Read-only Properties](#read-only-properties)
    - [Configuration](#configuration-1)
- [String Truncate](#string-truncate)
    - [Configuration](#configuration-2)
- [Multiline Text Field Property](#multiline-text-field-property)
    - [Configuration](#configuration-3)

You can customize entity properties as well. For example, you can change display name, add description, hide it or change property column order.

## Fluent API

```csharp
optionsBuilder.ConfigureEntity<Address>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ConfigureProperty(address => address.Id, propertyBuilder =>
    {
        propertyBuilder
            .SetDescription("Item identifier.")
            .SetOrder(2);
    });

    entityOptionsBuilder.ConfigureProperty(address => address.ContactPhone, propertyBuilder =>
    {
        propertyBuilder
            .SetDisplayName("Phone")
            .SetDescription("Address contact phone.")
            .SetOrder(1);
    });

    entityOptionsBuilder.ConfigureProperty(address => address.PostalCode, propertyBuilder =>
    {
        propertyBuilder.SetIsHidden(true);
    });

    entityOptionsBuilder.ConfigureProperty(address => address.City, propertyBuilder =>
    {
        propertyBuilder.SetDisplayName("Town");
    });
});
```

## Data Attributes

Properties also customizable via attributes.

**NetForgeEntityAttribute**

```csharp
[NetForgeProperty(DisplayName = "Custom property display name", Description = "Custom property description.", Order = 5)]
public string Property { get; set; }
```
**Built-in `Description` and `DisplayName` Attributes**

```csharp
[Description("Custom property description.")]
[DisplayName("Custom property display name")]
public string Property { get; set; }
```

## Display Formatting

You can configure the display format for the properties values. See [string.Format](https://learn.microsoft.com/en-us/dotnet/standard/base-types/composite-formatting#format-string-component).

**Using Data Attributes**

You can apply the `[NetForgeProperty]` attribute to an entity property and specify the display format:

```csharp
[NetForgeProperty(DisplayFormat = "{0:C}")]
public decimal Price { get; set; }
```

In this example, the Price property will be displayed using the currency format.

**Using Fluent API**

Alternatively, you can use the Fluent API to configure the display format and format provider for an entity property:

```csharp
services.AddNetForge(optionsBuilder =>
{
    optionsBuilder.ConfigureEntity<Product>(entityOptionsBuilder =>
    {
        entityOptionsBuilder.ConfigureProperty(product => product.Price, propertyBuilder =>
        {
            propertyBuilder.SetDisplayFormat("{0:C}");

            // Use Euro as a currency.
            propertyBuilder.SetFormatProvider(CultureInfo.GetCultureInfo("fr-FR"));
        });
    });

    // Other settings...
});
```
## Data Sorting

You can apply alphabet sorting to some properties. By default, they are not sortable.

It is configurable via `[NetForgeProperty]` and `Fluent API`.

**Using Data Attribute**

```csharp
[NetForgeProperty(IsSortable = true)]
public string Name { get; set; }
```

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(shop => shop.OpenedDate, builder =>
{
    builder.SetIsSortable(true);
});
```

You can sort multiple properties at once. It can be achieved by pressing sort buttons with `CTRL`.

Sorting can be cancelled by pressing on it with `ALT`.

## Calculated Properties

Calculated properties are properties that don't have a direct representation in your database but are computed based on other existing properties. These properties can be useful for displaying calculated values in the admin panel.

They behave like an ordinary property, but have less functionality.

```csharp
entityOptionsBuilder.ConfigureCalculatedProperty(address => address.FullAddress, propertyBuilder =>
{
    propertyBuilder.SetDisplayName("Full Address");
});
```

## Display Properties as Title Case

By default, all entity properties are displayed in Title Case.

For example, the `Product` entity will have the property `StockQuantity`. By default, it will be displayed as `Stock Quantity` in the admin panel.
This behavior can be disabled, and the entities will use CamelCase display instead.

```csharp
services.AddNetForge(optionsBuilder =>
{
    optionsBuilder.DisableTitleCaseProperties();
});
```

## Default Values

Users can customize the value used for displaying the empty record values. By default, it will be displayed as "-" (a dash).

**Using Fluent API**

```csharp
optionsBuilder.ConfigureEntity<User>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ConfigureProperty(user => user.DateOfBirth,
        propertyBuilder => propertyBuilder.SetEmptyValueDisplay("N/A"));
});
```

**Using Attribute**

```csharp
[NetForgeProperty(EmptyValueDisplay = "N/A")]
public string Property { get; set; }
```

## Navigation Properties

You can read about navigation properties [here](docs/NAVIGATIONS.md).

## Exclude All Properties and Include Specific Only

You can exclude all properties and include only specific ones. It works with both ordinary and navigation properties.

**Using Fluent API**

```csharp
optionsBuilder.ConfigureEntity<User>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ExcludeAllProperties();
    entityOptionsBuilder.IncludeProperties(user => user.Id, user => user.Name);
});
```

Or you can include specific properties using the **Attribute**:
```csharp
[NetForgeProperty]
public string Property { get; set; }
```

## Exclude Property from Query

You can explicitly control whether a property should be excluded from the data query.

**Using Fluent API**

```csharp
optionsBuilder.ConfigureEntity<User>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ConfigureProperty(user => user.DateOfBirth,
        propertyBuilder => propertyBuilder.SetIsExcludedFromQuery(true));
});
```

**Using Data Attribute**

```csharp
[NetForgeProperty(IsExcludeFromQuery = true)]
public string Property { get; set; }
```

## Formatting Property as HTML

You can configure certain entity properties to be rendered as HTML content in the data grid. This feature ensures that HTML tags within these properties are not escaped, allowing for richer and more dynamic data presentation.

**Using Fluent API**

```csharp
optionsBuilder.ConfigureEntity<User>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ConfigureProperty(user => user.Id,
        propertyBuilder => propertyBuilder.SetDisplayAsHtml(true));
});
```

**Using Data Attribute**

```csharp
[NetForgeProperty(DisplayAsHtml = true)]
public string Property { get; set; }
```

## Generated Properties

Generated properties will not be displayed on the create or edit entity pages. Entity framework example of generated property:

```csharp
[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public DateTime CreatedAt { get; set; }
```

## Rich Text Field

RTF provides some common text formatting options like paragraphs, links, tables, etc.
The [ClassicEditor of CKEditor 5](https://ckeditor.com/docs/ckeditor5/latest/examples/builds/classic-editor.html) is used by the admin panel.

The configuration is the following:

**Using Data Attribute**
```csharp
[NetForgeProperty(IsRichTextField = true)]
public required string Description { get; set; }
```

**Using Fluent API**
```csharp
optionsBuilder.ConfigureEntity<Product>(entityOptionsBuilder =>
{
    entityOptionsBuilder.ConfigureProperty(product => product.Description,
        propertyBuilder => propertyBuilder.SetIsRichTextField(true));
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public DateTime CreatedAt { get; set; }
```

## Image Properties

You can add properties that will be displayed as images.

### Configuration

**Using Fluent API**

You can create your own implementation of `IUploadFileStrategy` interface and pass it to `SetUploadFileStrategy` configuration method.

This interface has methods `UploadFileAsync` that is calling when file is uploaded and `GetFileSource` that is calling when file should be displayed.

We have some examples of strategies [here](demo/Saritasa.NetForge.Demo/Infrastructure/UploadFiles/Strategies).

```csharp
entityOptionsBuilder.ConfigureProperty(shop => shop.BuildingPhoto, builder =>
{
    builder
        .SetIsImage(true)
        .SetUploadFileStrategy(new UploadBase64FileStrategy());
});
```

### Max image size

You can set max image size in the application. Default value for max image size is 10 MB.

``` csharp
services.AddNetForge(optionsBuilder =>
{
    optionsBuilder.SetMaxImageSize(15);
});
```

## Read-only Properties

You can mark a property as read only. Such property cannot be changed on create and edit pages.

### Configuration

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(product => product.UpdatedDate, builder =>
{
    builder.SetIsReadOnly(true);
});
```

**Using Data Attribute**

```csharp
[NetForgeProperty(IsReadOnly = true)]
public string Property { get; set; }
```

## String Truncate

You can set the max characters amount for string properties.

### Configuration

**Global**

You can set max characters for the all strings. Default value is 50.

```csharp
services.AddNetForge(optionsBuilder =>
{
    optionsBuilder.SetTruncationMaxCharacters(60);
});
```

You can disable this behavior in this way:

```csharp
services.AddNetForge(optionsBuilder =>
{
    optionsBuilder.DisableCharactersTruncation();
});
```

**For the Property**

You can set max characters to each property individually.

**Using Data Attribute**

```csharp
[NetForgeProperty(TruncationMaxCharacters = 20)]
public string Name { get; set; }
```

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(shop => shop.Name, builder =>
{
    builder.SetTruncationMaxCharacters(25);
});
```

## Multiline Text Field Property

You can mark a property as multiline text field. It allows input of text in several text rows. Disabled by default.

### Configuration

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(address => address.Street, builder =>
{
    builder.SetIsMultiline();
});
```

**Using Data Attribute**

```csharp
[MultilineText]
public required string Street { get; set; }
```

Also, there are some auxiliary properties that are used in the multiple text field.

**Number of lines**

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(address => address.Street, builder =>
{
    builder.SetIsMultiline(lines: 15); // sets the lines value as 15
});
```

**Using Data Attribute**

```csharp
[MultilineText(Lines = 15)]
public required string Street { get; set; }
```

**Max Number of Lines**

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(address => address.Street, builder =>
{
    builder.SetIsMultiline(maxLines: 15); // sets the max lines value as 15
});
```

**Using Data Attribute**

```csharp
[MultilineText(MaxLines = 15)]
public required string Street { get; set; }
```

**Auto Grow**

`IsAutoGrow` property identifies whether the height of the text field automatically changes with the number of lines of text.

**Using Fluent API**

```csharp
entityOptionsBuilder.ConfigureProperty(address => address.Street, builder =>
{
    builder.SetIsMultiline(autoGrow: true);
});
```

**Using Data Attribute**

```csharp
[MultilineText(IsAutoGrow = true)]
public required string Street { get; set; }
```