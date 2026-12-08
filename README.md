# service-mesh

`service-mesh` holds the Service Mesh API Specification and its language specific
contract libraries (Go and Ruby are currently supported). The 
specification defines the contract between application code
and a transport-specific runtime. The contracts are the types and interfaces
that transports implement and applications call.

- [spec](spec/): the Service Mesh API Specification.
- [go](go/): the Go contract, module `github.com/Paymentbox-com/service-mesh/go`, package `mesh`.
- [ruby](ruby/): the Ruby contract, gem `service_mesh`, module `ServiceMesh`.

Each directory has its own version and is released on its own. Its release
tags carry the directory's name as a prefix, such as `go/v0.6.0`. The
Development section of each directory's README covers development for that
directory's contents and releasing new versions of the specification or contract
libraries.
