This article will provide a quick overview on the different ways in which object data interacts with Duality.

# Introduction

When defining a new custom object type such as Components or Resources, chances are that they will contain data, like health points, score values, follow targets or something similar. As part of your editor workflow and when running your game, Duality will need to interact with this data in three different ways - and while you usually don't need to worry about that, it can sometimes be useful to know what happens behind the scenes. The following sections will detail how exactly Duality will approach your objects, and what you can do to influence this.

## Basics: Field and Properties

There are two different language constructs in C# that are closely related to data storage: Fields and properties. They may look similar at first, but they serve very different purposes. In a custom Component or class, you can define them like this:

```C#
public class Foo : Component
{
    // Field
    private float health = 100.0f;
    
    // Property
    public float Health
    {
        get { return this.health; }
        set { this.health = value; }
    }
}
```

**A field defines a slot** in your object that can hold a value. It's a variable that belongs to an object and it's purpose is to store data, like the `health` field storing a floating point number that represents how well the object is. This is pure data that can be read and written without causing much of a stir. Usually, fields are also declared as `private`, so no other object is allowed to access it - it's none of anyone's business, except for the object it belongs to.

```C#
private float health = 100.0f;
```

On the other hand, **a property defines an access point** to retrieve or modify a value. In most cases, a property will act a `public` surface for an object's private data, gracefully allowing the object to react to changes from the outside, or transform its internal data before handing it to anyone else.

```C#
public float Health
{
    get { return this.health; }
    set { this.health = value; }
}
```

Hiding data in private fields while providing public access points also allows you to define read-only variables (by omitting the setter) and helps you to think about what information an object really needs to expose, and which of it is really just an implementation detail.

# Inspection

The Object Inspector communicates with your objects similar to how your objects communicate with each other: Using the public API surface that you define. When displaying an object, it iterates over all **public properties** and provides a specialized editor for each. If one of those properties has no setter, it will be displayed read-only.

## Member Attributes

To change this behavior on a member-by-member basis, you can decorate them with `EditorHintX` attributes which will be evaluated by the Object Inspector when it decides how to display your object:

- `[EditorHintFlags(flags)]` allows you to specify any combination of the following:
  - `Invisible` will hide a member from the inspector when it would be visible otherwise. Hint: You can also use this with Component and Resource class definitions to make the editor skip them in Create menus.
  - `Visible` will show an otherwise hidden member in the inspector, such as properties declared as `private`.
  - `ReadOnly` will make the inspector display a member as read-only even though it might actually be writable.
  - `ForceWriteback` is a bit of a specialized matter: When you define a property of a reference type, this flag will make sure that modifying the returned child object in the inspector will trigger re-assigning it using your setter method. This allows you to react to changes that would otherwise go unnoticed.
  - `AffectsOthers` is a usability hint to the inspector that, after changing this value, it should update its display of all other properties of the same object as well, because they might have changed.
- `[EditorHintRange(min, max)]` allows you to set minimum and maximum values for your property. An optional extended version distinguishes between reasonable minmax (slider input) and limiting minmax (text field input). This only affects how the editor will display things. You can still assign whatever you like in code.
- `[EditorHintIncrement(value)]` allows you to adjust the size of a single value increment in a number editor and its slider.
- `[EditorHintDecimalPlaces(places)]` allows you to specify how many decimal places of a number are displayed in its editor. Users can still enter more accurate numbers manually.

## Custom Editors

To take all matters into your own hands, you can also go the extra mile and implement a custom editor for any object type, or even groups of object types that share a certain interface. Property editors are defined in editor plugins, which is a topic on its own that shouldn't be opened up in detail at this point - however, you can find some samples [here](/AdamsLair/duality/tree/master/DualityEditor/Controls/PropertyEditors) and [here](/AdamsLair/duality/tree/master/DualityEditorPlugins/EditorBase/PropertyEditors).

# Serialization

ToDo

# Cloning

ToDo