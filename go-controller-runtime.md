# Kubernetes controller-runtime Patterns in Go

## Reconciliation

In Kubernetes controller-runtime, a Reconciler watches a primary resource and re-processes it whenever the resource or its dependents change. The Reconcile method receives a Request containing the namespaced name of the object and returns a Result that may request a requeue. The controller gets a reference to the API server client via the manager, not by constructing one directly. Error handling uses apierrors.IsNotFound from k8s.io/apimachinery/pkg/api/errors to distinguish between a deleted resource and a real API failure.

## RBAC Markers

Controller-runtime uses kubebuilder markers to generate RBAC manifests and CRD schemas. The marker +kubebuilder:rbac specifies which API groups, resources, and verbs the controller needs. These markers are placed as comments above the Reconcile method. The controller-gen tool reads them and produces YAML manifests. A typical controller needs get, list, watch on the primary resource and create, update, patch, delete on resources it manages.

## Manager Lifecycle

The controller-runtime manager coordinates multiple controllers, provides shared caches, and handles leader election. When building a manager with ctrl.NewManager, you pass a rest.Config and manager.Options. Leader election is configured via LeaderElection and LeaderElectionID fields in the options. The manager runs all registered controllers when manager.Start is called with a context. Controllers register via SetupWithManager, which takes the manager and returns an error.

## Context Usage

In Go, the context package is central to controller-runtime. Every Reconcile call receives a context.Context as its first argument. The logger is extracted with log.FromContext(ctx), which returns a logr.Logger enriched with the reconcile request metadata. Clients accept context for cancellation and timeout. When the manager shuts down, it cancels the context, which propagates to all active reconciliations.

## Watch Predicates

Controller-runtime watches use predicates to filter which events trigger reconciliation. The builder pattern in ctrl.NewControllerManagedBy(mgr).For() specifies the primary resource. Owns() adds watches on owned resources with automatic owner reference mapping. Watches() adds custom watches with an event handler. Predicates like predicate.GenerationChangedPredicate filter out status-only updates that do not change spec.
