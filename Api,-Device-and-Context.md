# GPApi
GPApi — the interface that allows to get runner devices. (For example, CUDA, Metal or OpenCL)

It is divided into two groups:
- ### GPSyncApi
  Allows you to interact with the device blocking the current thread. 
- ### GPAsyncApi
  Allows you to interact with the device asynchronously via suspend functions. This makes it possible to use the library on the Web to call WebGPU.
Asynchronous calls are used in almost all device-related calls. (Not used for program compilation)

Each view has its own representations of objects that are created further.

> **All further examples will use GPSyncApi for simplicity.**

There are several ways to get an Api object:
```kotlin
// Returns the most suitable api for the current OS
val defaultApi = GPSyncApi.getDefault() 

// Returns all available APIs for the current OS
val allApis = GPSyncApi.getAll()

// Returns specific API
val cuda = GPSyncApi.getByType(GPType.CUDA)!!
```

Some APIs may be supported on one system, and may not be supported on another. Therefore, it is recommended to use `getDefault()`.

You can check result by getting `type` field.

# GPDevice
GPDevice is a representation of a device in code (GPU or CPU). It allows you to get information about it, and also create contexts.

There are also several ways to get the device:
```kotlin
// Returns default device
val defaultDevice = api.defaultDevice

// Returns all devices
val allDevices = api.devices
```

It contains several fields with information:
- `name` - device name (for CPU it will return "CPU")
- `isAccelerated` - indicates whether the device supports hardware acceleration (simply: is GPU or not)

# GPContext

A context is an object that will be used to perform computations. One device can have multiple contexts.

To create a context, call the following device method:
```kotlin
val context = device.createContext()
```

Each context stores the memory it has allocated, as well as the compiled programs.
When a context is no longer needed, the `dispose()` method must be called to clean up all the memory it occupied:

```kotlin
context.dispose()
```