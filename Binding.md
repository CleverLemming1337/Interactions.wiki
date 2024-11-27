A binding is a generic struct containing a value of its wrapped type. When the value is changed, the app is re-rendered.

It is created with the `@State` property wrapper.

If you want to give the binding (instead of its value) to a function or initializer, use the `$` wrapper.