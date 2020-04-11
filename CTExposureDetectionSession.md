# CTExposureDetectionSession

Performs exposure detection bad on previously collected proximity data and keys.

``` swift
open class CTExposureDetectionSession: NSObject
```

## Inheritance

`NSObject`

## Properties

### `dispatchQueue`

This property holds the the dispatch queue used to invoke handlers on. If this property isn't set, the framework uses the main queue.

``` swift
var dispatchQueue: DispatchQueue
```

### `maxKeyCount`

This property contains the maximum number of keys to provide to this API at once. This property's value updates after each operation complete and before the completion handler is invoked. Use this property to throttle key downloads to avoid excessive buffering of keys in memory.

``` swift
var maxKeyCount: Int
```

## Methods

### `activate(completion:)`

Activates the session and requests authorization for the app with the user. Properties and methods cannot be used until this completes successfully.

``` swift
open func activate(completion inCompletion: CTErrorHandler? = nil)
```

### `invalidate()`

Invalidates the session. Any outstanding completion handlers will be invoked with an error. The session cannot be used after this is called. A new session must be created if another detection is needed.

``` swift
open func invalidate()
```

### `addPositiveDiagnosisKeys(_:completion:)`

Asynchronously adds the specified keys to the session to allow them to be checked for exposure. Each call to this method must include more keys than specified by the current value of <maxKeyCount>.

``` swift
open func addPositiveDiagnosisKeys(_ inKeys: [Any], completion inCompletion: CTErrorHandler? = nil)
```

### `finishedPositiveDiagnosisKeys(completion:)`

Indicates all of the available keys have been provided. Any remaining detection will be performed and the completion handler will be invoked with the results.

``` swift
open func finishedPositiveDiagnosisKeys(completion inFinishHandler: CTExposureDetectionFinishHandler? = nil)
```

### `getContactInfo(handler:)`

Obtains information on each incident. This can only be called once the detector finishes. The handler may be invoked multiple times. An empty array indicates the final invocation of the hander.

``` swift
open func getContactInfo(handler inHandler: CTExposureDetectionContactHandler? = nil)
```
