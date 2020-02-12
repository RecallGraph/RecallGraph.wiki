This page contains a glossary of terms defined in the context of _RecallGraph_. Understanding these terms is a prerequisite to following the API docs and using the service effectively.

# Event Log
## Event
An event is a record of a write operation pertaining to a single document (vertex/edge) that takes place through _RecallGraph_'s API. The write operation is one of _create_, _update_, or _delete_. An event object contains information on a number of parameters related to the write op:
1. The `_id`, `_key` and `_rev` of the document which was written.
1. The _type_ of event - one of `created`, `updated` or `deleted`.
1. The UNIX timestamp (in seconds) of the instant when the write happened. This is also referred to as the **transaction time**. Decimal precision - 5 decimal points, ie., 10μs.
1. The sequence number of the write operation - this tracks the number of times this document was written, including creates, updates and deletes.
1. Distance from last [snapshot](#Snapshot).
1. Distance to next [snapshot](#Snapshot) (which may or may not exist yet).

## Diff
A reversible delta between two JSON objects, computed using the [JSON Patch (RFC6902)](https://tools.ietf.org/html/rfc6902) standard. This delta itself is represented as a JSON array of objects. For more information on its schema/format, refer to the aforementioned link.

## Command
A container of a single (forward) [Diff](#Diff) array. This is the storage unit for the difference between two successive [events](#Event) that occur on a single document (vertex/edge). The command also contains a reference to the `_id` of the document whose change it records.

## Snapshot
After every configurable number of write [events](#Event) on a document, a snapshot of the current state of the document is recorded in its entirety. This can later be used to quickly rebuild a document's state at a particular point in the past, without having to replay all the events starting from the creation of the document upto that instant.

Instead, if a nearby snapshot is found (before or after the instant), it can be used as a starting point from where to replay the events, thus saving some computation time. In case the snapshot is in the future w.r.t. the instant asked for, the events are replayed in reverse chronological order, with their corresponding [diffs](#Diff) being first reversed before being applied.

# Patterns
## Glob Pattern
A string containing a pattern that is accepted by [minimatch](https://realguess.net/2014/07/05/extended-pattern-matching/) (extglob, globstar, brace expansion and any valid combinations thereof).

## Brace Pattern
A string containing a valid [brace expansion pattern](https://www.npmjs.com/package/brace-expansion).

# Scopes
Many of _RecallGraph_'s queries are executed within the confines of a _scope_. A _scope_ defines a **restriction boundary** on the data that should considered for a query. There are 5 types of scope.

## Database Scope
This is essentially an unrestricted scope, i.e. it allows the entire database to be scanned during the query (barring _RecallGraph_'s own service collections).

## Graph Scope
This scope restricts the query to only look within the collections that belong to one or more (named) graphs whose names match a specified [glob](#Glob-Pattern) pattern. The pattern is passed as a query parameter.

## Collection Scope
This scope restricts the query to only look within collections whose names match a specified [glob](#Glob-Pattern) pattern. The pattern is passed as a query parameter.

## Node-Glob Scope
This scope restricts the query to only look within those nodes whose `_id` matches a specified [glob](#Glob-Pattern) pattern. The pattern is passed as a query parameter.

## Node-Brace Scope
This scope restricts the query to only look within those nodes whose `_id` matches a specified [brace](#Brace-Pattern) pattern. The pattern is passed as a query parameter.

# Path
A pattern used to select a particular scope to scan. These are defined as follows:
    1. `/` - **The root path**. This tells the log builder to basically pick everything - the entire database for logging - every user-defined collection and every node (existing and deleted) therein.
    1. `/g/*` - **Named Graph**. A path that starts with `/g/` followed by a valid selector for named graphs within the database. The selector (`*`) can be any pattern supported by [minimatch](https://realguess.net/2014/07/05/extended-pattern-matching/) (extglob, globstar, brace expansion and any valid combinations thereof).
    1. `/c/*` - **Collection**. A path that starts with `/c/` followed by a valid selector for collections within the database. The selector (`*`) can be any pattern supported by minimatch.
    1. `/ng/*` - **Node Glob**. A path that starts with `/ng/` followed by a valid selector for node **ids** within the database. The selector (`*`) can be any pattern supported by minimatch.
    1. `/n/*` - **Node Brace**. A path that starts with `/n/` followed by a valid selector for node **ids** within the database. The selector (`*`) is restricted to [brace expansion patterns](https://www.npmjs.com/package/brace-expansion) only. This is much faster than a node glob scan, and should be the preferred node selection pattern wherever possible.


# Filter