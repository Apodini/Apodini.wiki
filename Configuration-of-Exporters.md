The `configuration` variable of the `WebService` allows developers to specify various settings of the Apodini web service. The probably most important one is the configuration of the Exporters, so what interfaces of the declaratively defined web service are exposed. Of course, the DSL of Apodini should also allow the developer to configure the exporters themselves, so for example what Encoding/Decoding strategy should be used by the exporter. 
This results in certain requirements that the ExporterConfiguration must fulfill. First, the exposed interfaces should be configurable via exporters as well as the exporters themselves. Furthermore, associated exporters, as for example the `REST` exporter and the `OpenAPI` exporter should be able to share their configuration without the need for the developer to pass the configuration twice.

Apodini's DSL implements these requirements in the following way. This example shows the definition of the `REST` interface exporter that exposes the `WebService` via a RESTful API.

```swift
import Apodini
import ApodiniREST

public struct Example: WebService {
    public var configuration: Configuration { 
        REST()
    }
}
```

Furthermore, as stated by our requirements, exporters should be configurable. An example would be the custom specification of the Encoding strategy of the `REST` exporter. By default, the `REST` exporter uses a `JSONEncoder` with the `.prettyPrinted` and `.withoutEscapingSlashes` options and a `JSONDecoder` with only the standard options.

```swift
import Foundation
import Apodini
import ApodiniREST

public struct Example: WebService {
    private var jsonEncoder: JSONEncoder {
        let encoder = JSONEncoder()
        encoder.outputFormatting = .prettyPrinted
        encoder.dateEncodingStrategy = .iso8601
        return encoder
    }

    public var configuration: Configuration { 
        REST(encoder: jsonEncoder)
    }
}
```

This can be done for all kinds of coding strategies, for example XML, but this requires the developer to write an extension for the respective coder which conforms to the `AnyEncoder` or `AnyDecoder` protocol of the `ApodiniREST` target. This protocol specifies a `func encode<E>(_ encodable: E, to body: inout ByteBuffer, headers: inout HTTPHeaders)` and a `func decode<D>(_ type: D.Type, from data: Data) throws -> D where D: Decodable` function that must be implemented by the user. This is required since the RESTful routes are handled by Vapor which requires such a function (via the `ContentEncoder` or `ContentDecoder` protocol). An example with XML Coders would be the following:

```swift
import Foundation
import Apodini
import ApodiniREST
import SotoXML

public struct Example: WebService {
    public var configuration: Configuration { 
        REST(encoder: XMLEncoder(), decoder: XMLDecoder())
    }
}

extension XMLEncoder: AnyEncoder {
    public func encode<E>(_ encodable: E, to body: inout ByteBuffer, headers: inout HTTPHeaders) throws where E: Encodable {
        headers.contentType = .xml
        try body.writeBytes(self.encode(encodable))
    }

    private func encode<E>(_ value: E) throws -> Data where E: Encodable {
        let element: XML.Element = try self.encode(value)
        return element.xmlString.data(using: .utf8)!
    }
}

extension XMLDecoder: AnyDecoder {
    public func decode<D>(_ type: D.Type, from data: Data) throws -> D where D: Decodable {
        let xmlElement = try XML.Element(xmlData: data)
        return try self.decode(type, from: xmlElement)
    }
}
```

This now encodes and decodes all messages coming from or to RESTful routes in the XML format. Of course, these coding configurations can be extended to an arbitrary coding format, the developer just needs to let the coder conform to the `AnyEncoder` or `AnyDecoder` protocol and therefore implement the respective coding functions.

Furthermore, the `REST` exporter provides a parameter to enable case-insensitive routing with the parameter `caseInsensitiveRouting`. By default, this parameter is set to `false`, conforming to the actual URL standards.

