A toggle represents a Boolean state value. It can be toggled with its assigned key.

## `init(label:key:isOn:)`
* `label: String? = nil`: Label to be displayed before the toggle. If it‘s null, no label is displayed.
* `key: Key`: Key to toggle the state.
* `isOn: StateItem<Bool>`: Binding that represents toggle state.

## Notes
* Label is aligned left within a space of 30.