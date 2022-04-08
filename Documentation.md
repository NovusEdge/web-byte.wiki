# Overview
Package [`web-byte`](https://github.com/NovusEdge/web-byte) implements a web server utility.

The definition of the types in the package, and the respective functions can be found below.

# Index
[Overview](#overview)<br>
[type ByteServer](#type-byteserver)<br>
&emsp;[func MakeByteServer(servingPort uint32, serverHandler http.Handler) (*ByteServer, error)](#func-makebyteserverservingport-uint32-serverhandler-httphandler-byteserver-error)<br>
&emsp;[func (bs *ByteServer) Serve() error](#func-bs-byteserver-serve-error)<br>
&emsp;[func (bs *ByteServer) AddHandler(pattern string, handleFunc func(http.ResponseWriter, *http.Request))](#func-bs-byteserver-addhandlerpattern-string-handlefunc-funchttpresponsewriter-httprequest)<br>

### type ByteServer

```go
type ByteServer struct {
	// Handlers holds a mapping of respective patterns and functions
	// used by the server.
	Handlers map[string]func(w http.ResponseWriter, _ *http.Request)

	// ServingPort specifies the port on which the server will serve.
	ServingPort uint32

	// Handler specifies the main handler for the server.
	Handler http.Handler
}
```

[`ByteServer`](#type-byteserver) implements a web server.

This type makes use of [`net/http`](https://pkg.go.dev/net/http@go1.18) to implement a simple template-like server for users to define and flesh out according to their requirements.

### func MakeByteServer(servingPort uint32, serverHandler http.Handler) (*ByteServer, error)

```go
func MakeByteServer(servingPort uint32, serverHandler http.Handler) (*ByteServer, error)
```

[MakeByteServer()](#func-makebyteserverservingport-uint32-serverhandler-httphandler-byteserver-error) creates a new instance of [`ByteServer`](#type-byteserver) and returns a pointer to it. The function takes the following arguments:

- `servingPort` Type: uint32<br>
<t>`servingPort` specifies the port on which to serve.

- `serverHandler` Type: [http.Handler](https://pkg.go.dev/net/http@go1.18#Handler)<br>
<t>`serverHandler` specifies the main handler for the server.

### func (bs *ByteServer) Serve() error

```go
func (bs *ByteServer) Serve() error
```

[Serve](#func-bs-byteserver-serve-error) starts the serving process of the server.


### func (bs *ByteServer) AddHandler(pattern string, handleFunc func(http.ResponseWriter, *http.Request))

```go
func (bs *ByteServer) AddHandler(pattern string, handleFunc func(http.ResponseWriter, *http.Request))
```

[AddHandler](#func-bs-byteserver-addhandlerpattern-string-handlefunc-funchttpresponsewriter-httprequest) adds a handler function to the server.

It takes the following arguments:

- `pattern` Type: string<br>
<t>is used to register the handle function for a given pattern.

- `handleFunc` Type: `func(http.ResponseWriter, *http.Request)`<br>
<t>defines a handler function for the server to use for the respective `pattern`

