# etcd Client v3 and gRPC Patterns in Go

## Leader Election

The etcd client v3 in Go provides leader election through the concurrency package at go.etcd.io/etcd/client/v3/concurrency. A session wraps a lease that is kept alive as long as the process is running. An election is created from a session with a prefix key. The Campaign method blocks until the caller becomes leader. Resign releases leadership. Observe returns a channel of leader values for watching leadership changes.

## Client Connection

The etcd Go client uses gRPC under the hood. Connection is established with clientv3.New which takes a clientv3.Config containing Endpoints, DialTimeout, and optional TLS configuration. The client supports context-based cancellation on all operations. Key-value operations use client.Put, client.Get, and client.Delete. Transactions use client.Txn(ctx).If().Then().Else().Commit() for compare-and-swap patterns.

## Watches

Etcd watches in Go use the client.Watch method which returns a WatchChan (channel of WatchResponse). Each WatchResponse contains Events with type PUT or DELETE and the key-value data. Watches can start from a specific revision using clientv3.WithRev. The watch is cancelled by cancelling the context passed to Watch.

## Go Concurrency Patterns

Go concurrency patterns in distributed systems typically use goroutines with channel-based coordination. A common pattern is the worker pool where a fixed number of goroutines read from a shared channel. Context cancellation propagates shutdown signals. The errgroup package from golang.org/x/sync/errgroup combines WaitGroup with error propagation, cancelling remaining goroutines on first error.

## gRPC Streaming

gRPC services in Go are defined in proto files and generated with protoc. Server streaming RPCs return a stream object. The server calls stream.Send repeatedly and returns nil when done. The client calls stream.Recv in a loop until it receives io.EOF. Bidirectional streaming uses the same stream object for both Send and Recv. Interceptors (UnaryInterceptor, StreamInterceptor) wrap handlers for logging, auth, and metrics.
