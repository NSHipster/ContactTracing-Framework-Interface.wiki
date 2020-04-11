# CTSelfTracingInfoRequest

Requests the daily tracing keys used by this device to share with a server.

``` swift
open class CTSelfTracingInfoRequest: NSObject
```

## Inheritance

`NSObject`

## Properties

### `completionHandler`

This property invokes this completion handler when the request completes and clears the property to break any potential retain cycles.

``` swift
var completionHandler: CTSelfTracingInfoGetCompletion?
```

### `dispatchQueue`

This property holds the the dispatch queue used to invoke handlers on. If this property isn't set, the framework uses the main queue.

``` swift
var dispatchQueue: DispatchQueue?
```

## Methods

### `perform()`

Asynchronously performs the request to get the state, and invokes the completion handler when it's done.

``` swift
open func perform()
```

### `invalidate()`

Invalidates a previously initiated request. If there is an outstanding completion handler, the framework will invoke it with an error.

``` swift
open func invalidate()
```

Don't reuse the request after this is called. If you require another request, create a new one.
