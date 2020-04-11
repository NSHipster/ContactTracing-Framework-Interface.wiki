# CTStateGetRequest

Requests whether contact tracing is on or off on the device.

``` swift
open class CTStateGetRequest: NSObject
```

## Inheritance

`NSObject`

## Properties

### `completionHandler`

This property holds the completion handler that framework invokes when the request completes. The property is cleared upon completion to break any potential retain cycles.

``` swift
var completionHandler: CTErrorHandler?
```

### `dispatchQueue`

This property holds the the dispatch queue used to invoke handlers on. If this property isn't set, the framework uses the main queue.

``` swift
var dispatchQueue: DispatchQueue?
```

### `state`

This property contains the snapshot of the state when the request was performed. It's valid only after the framework invokes the completion handler.

``` swift
var state: Int32
```

## Methods

### `perform()`

Asynchronously performs the request to get the state, and invokes the completion handler when it's done.

``` swift
open func perform()
```

### `invalidate()`

Invalidates a previously initiated request. If there is an outstanding completion handler, the framework will invoke it with an error.
Don't reuse the request after this is called. If you require another request, create a new one.

``` swift
open func invalidate()
```
