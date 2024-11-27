A TextField stores entered text as a [[Binding]].

When its key is pressed, the text field listens for keys pressed until enter or escape is pressed.

## `init(key:_:placeholder:text:showShortcut:)`
* `key: Key`: Key to enter the text field
* `_: String`: Label
* `placeholder: String`: Text to display when field is empty
* `text: Binding<String>`: A [[binding]] to the entered text
* `showShortcut: Bool = true`: Whether to show the key to enter the field or not (default is true)