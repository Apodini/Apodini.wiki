A common use case in software development are CLI arguments (eg. /run --number=3) that can alter the runtime behavior of a program. They pass information to the executable that triggers a certain functionality or sets a certain option. This allows for greater flexibility of the program. 

## CLI argument parsing with the Swift Argument Parser

With CLI argument parsing in the `WebService` we want to achieve exactly this kind of flexibility. This enables us to change the runtime behavior of the `WebService` even after the source code was already compiled to an executable. 
In order to achieve this, we integrate the `swift-argument-parser` library (https://github.com/apple/swift-argument-parser) into the `WebService`. This library is an officially supported Apple library and offers lots of functionality, but as of now it's still under active development and hasn't gotten to a "stable" v1.0 release yet. The argument parser makes it really easy to parse command line parameters in Swift in a type-safe way with the use of Property wrappers.

First state the dependency in the `Package.swift` like that:

```
dependencies: [
    .package(url: "https://github.com/apple/swift-argument-parser", .upToNextMinor(from: "0.4.0"))
]
```

Now, the concept of CLI argument parsing in the Apodini `WebService` can be understood best with a direct code example since the implementation that has to be done by the Apodini developer is really easy and straightforward:

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Option
   var hostname: String
 
   @Option
   var port: Int

   var configuration: Configuration {
      HTTPConfiguration(hostname: hostname, port: port)
   }
}
```

The developer is able to state the required CLI-arguments directly in the `WebService` struct, decorated with one of the three argument types (property wrappers): `Argument`, `Option` or `Flag`.
* Arguments are values given by a user and are read in order from first to last. For example, this command is called with three file names as arguments:

`./WebService file1.swift file2.swift file3.swift`

A possible `WebService` implementation that parses these parameters looks like this:

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Argument
   var files: [String]
}
```

* Options are named key-value pairs. Keys start with one or two dashes (`-` or `--`), and a user can separate the key and value with an equal sign (`=`) or a space. This example command is called with two options:

`./WebService --count=5 --index 2`

A fitting `WebService` would be the following:

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Option 
   var count: Int
   @Option 
   var index: Int
}
```

* Flags are like options, but without a paired value. Instead, their presence indicates a particular value (usually true). This example command is called with two flags:

`./WebService --verbose --strip-whitespace`

A possible `WebService` implementation could look like this (Flags have to specify a default value, mostly this will be `false`):

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Flag 
   var verbose: Bool
   @Flag 
   var stripWhitespace: Bool
}
```

In the way we specified the `Argument`, `Option` and `Flag` parameters, these parameters are required. Therefore, they have to be specified during the start of the executable, else the `WebService` will fail with an error message like this: `Error: Missing <value>`.

Of course, the developer can specify default values for all parameters or make them optional, so he/she doesn't have to specify the values at every startup (especially useful for the development process). Similar to the examples above, this sample provides default values for every parameter (either with an actual value or an optional, which defaults to nil):

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Argument var files: [String] = []
   @Option var count: Int?
   @Option var index = 0
   @Flag var verbose = false
   @Flag var stripWhitespace = false
}
```

Additionally, the argument parser allows to specify configurations for the respective parameters. This allows for renaming of parameters, inversion name specification for flags, decoding options and much more. An example would be: 

```swift
import Apodini
import ArgumentParser

struct ExampleWebService: WebService {
   @Flag(name: .long)  // Parameter name is the name of the variable
   var stripWhitespace = false
   
   @Flag(name: .short)  // Name of parameter gets shortend to only the first letter
   var verbose = false

   @Option(name: .customLong("count"))  // Specify a name for the parameter ourselves
   var iterationCount: Int

   @Option(name: [.customShort("I"), .long])   // Offer multiple possibilities for the name of the parameter
   var inputFile: String

   @Flag(inversion: .prefixedNo).  // Inversion name is no-index
   var index = true

   @Flag(inversion: .prefixedEnableDisable)   // Name of parameters either enable-required-element or disable-required-element
   var requiredElement: Bool
}
```

This provides only a short excerpt about the capabilities of the Swift Argument Parser. Please refer to the documentation (https://github.com/apple/swift-argument-parser/tree/main/Documentation) for further functionalities.

## Use CLI arguments to alter runtime behavior of the WebService

