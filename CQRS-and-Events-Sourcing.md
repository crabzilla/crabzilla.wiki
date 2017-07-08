
## CQRS / Events Sourcing crash course

1. To know more about CQRS, please read [this](https://gist.github.com/kellabyte/1964094) 
2. To know more about Event Sourcing, please read [Event Sourcing in practice](https://ookami86.github.io/event-sourcing-in-practice/#title.md)

## Trade offs  in practice

[Greg Young: Don't write a new CQRS ES framework!](https://www.youtube.com/watch?v=LDW0QWie21s)

Since Crabzilla was not built to solve any specific business problem, let's check how it deal with [these practical problems](https://ookami86.github.io/event-sourcing-in-practice/#making-eventsourcing-work/01-issues-in-practice.md):

1. [Problem: Confusing Event Sourcing and Command Sourcing](https://ookami86.github.io/event-sourcing-in-practice/#making-eventsourcing-work/02-confusing-event-sourcing-with-command-sourcing.md)

Crabzilla is based on Event Sourcing.

2. [Problem: Side-effects](https://ookami86.github.io/event-sourcing-in-practice/#slide-38)

Crabzilla approach is based on the first solution of this slide: "Separate side-effect and state change". This allows you to apply past events in order to build your aggregate root state (forming a snapshot) without triggering any side effect, even if the services used by your aggregate root have side effects. The [VertxCommandHandlerVerticle](https://github.com/crabzilla/crabzilla/blob/master/crabzilla-vertx/src/main/java/crabzilla/vertx/verticles/CommandHandlerVerticle.java) is where all cache and database side effects occurs when a command is handled. The exception is when the services used by your aggregate root does have side effects. In this case **you** are responsible to manage idempotent processing or even doing rollbacks on side effects triggered by these services. For example, if you aggregate root uses 2 services with side effects but something goes wrong on the second service call, what do you should do? You may have to retry the command. Remember: you don't have 2PC transactions as a silver bullet anymore.

3. [Problem: Reporting & Queries](https://ookami86.github.io/event-sourcing-in-practice/#slide-42)

Crabzilla has an example where a query model (or read model) is populated by an implementation of [EventsProjector](https://github.com/crabzilla/crabzilla/blob/master/crabzilla-vertx-example1/src/main/java/crabzilla/example1/Example1EventProjector.java)

4. [Problem: Evolving events](https://ookami86.github.io/event-sourcing-in-practice/#slide-51)

Crabzilla approach is based on the third solution of the slide: Snapshotting. More specifically, before going into the database to scan for new events, Crabzilla will load the current [Snapshot](https://github.com/crabzilla/crabzilla/blob/master/crabzilla-core/src/main/java/crabzilla/model/Snapshot.java) from a [Caffeine](https://github.com/ben-manes/caffeine) LoadingCache. And Caffeine lets you to [plug the sync/async functions](https://github.com/ben-manes/caffeine/wiki/Population) to retrieve / compute the Snapshot instance. A reference about this subject is [Versioning in an Event Sourced System book](https://leanpub.com/esversioning).

5. [Problem: Concurrent writes](https://ookami86.github.io/event-sourcing-in-practice/#making-eventsourcing-work/18-concurrent-modifictations.md)

[VertxUnitOfWorkRepository](https://github.com/crabzilla/crabzilla/blob/master/crabzilla-vertx/src/main/java/crabzilla/vertx/repositories/VertxUnitOfWorkRepository.java) uses optimistic locking when appending [UnitOfWork](https://github.com/crabzilla/crabzilla/blob/master/crabzilla-core/src/main/java/crabzilla/model/UnitOfWork.java) instances. A command handling may fail because of a concurrency error. If you need a retry, you or your client will need to retry manually, since Vertx CircuitBreaker does not have retries (probably to not block the eventloop). Again, if the services used by your aggregates are side effect free, replaying commands is safe but if they aren't, you will have to manage it.



