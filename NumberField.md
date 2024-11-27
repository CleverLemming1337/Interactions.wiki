A number field is like a [[TextField]], but it can only store integers.

## `init(key:_:placeholder:text:showShortcut:)`
* `key: Key`: Key to enter the text field
* `_: String`: Label
* `text: Binding<Int>`: A [[binding]] to the entered text
* `showShortcut: Bool = true`: Whether to show the key to enter the field or not (default is true)