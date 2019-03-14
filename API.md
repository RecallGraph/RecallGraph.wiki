# evstore API
If you want some ready-to-use sample data to try out the API, just run the test suites once. It will populate the service collections and a few sample collections with a few thousand records - enough to try out all possible parameter combinations for the API calls described below.

_evstore_'s API is divided into two main categories:

1. A document API that serves to write+commit documents. On the surface, its contract is very similar to what is offered by ArangoDB's core REST API, but under the covers, it does a lot more than just persist the supplied nodes.
1. An event API that exposes the true power of the service - letting users _time-travel_ through the lifespan of individual nodes, whole collections, graphs or even the entire database. You can either view the history of (or rewind) a node or group of nodes to any point of time in the history of their existence - even resurrecting deleted nodes if required.

## Document
The following document write methods are to be used when you want event information to be atomically committed along with the node. An alternative approach to each of the _auto-commit_ methods described herein, is to break the process down into two distinct steps:

1. A succession of node writes using any of the other available means (Core REST API/AQL/Client), followed by
2. An explicit `commit` call, described in the [Event](#event) section below. This will collapse all the successive writes into a single _diff_ per node and persist an event for each diff.

Only _write_ methods are defined in this category, since a _read_ of the latest recorded state of a document (i.e., its `HEAD`) need not reference the underlying event log, and hence can be performed using the usual means available in the database. _Temporal Read_ methods are defined in the [Event](#event) section later.

### /document/{collection}
---
##### ***POST***
**Summary:** Create a document (vertex or edge).

**Description:** Creates a new document and adds it to the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection into which to add the document. | Yes | string |
| returnNew | query | Whether to return the newly updated object. Default `false` | No | boolean |
| silent | query | Whether to return anything in the response body. Default `false` | No | boolean |
| body | body | The JSON object/s to persist. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | The create call succeeded. For multiple docs, this is returned only if **ALL** documents were successfully created. | string |
| 400 | Invalid request body/params. Response body contains the error details. | object |
| 404 | The specified collection does not exist. | object |
| 412 | One or more documents could not be created (due to a conflict or some other failed pre-condition). A header X-Arango-Error-Codes is set, which contains a map of the error codes that occurred together with their multiplicities, as in: 1200:17,1205:10 which means that in 17 cases the error 1200 “revision conflict” and in 10 cases the error 1205 “illegal document handle” has happened. The error details are in the response body. | object |
| 500 | Default error response. | object |

##### ***PUT***
**Summary:** Replace a document or documents (vertex or edge).

**Description:** Replaces an existing document or documents and updates the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection into which to replace the document. | Yes | string |
| returnNew | query | Whether to return the newly updated object. Default `false` | No | boolean |
| returnOld | query | Whether to return the old object. Default `false` | No | boolean |
| silent | query | Whether to return anything in the response body. Default `false` | No | boolean |
| ignoreRevs | query | Whether to ignore a revision match before update. Default `true` | No | boolean |
| body | body | The JSON object/s to persist. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The replace call succeeded. For multiple docs, this is returned only if **ALL** documents were successfully replaced. | string |
| 400 | Invalid request body/params. Response body contains the error details. | object |
| 404 | The specified collection does not exist. | object |
| 412 | One or more documents could not be replaced (due to a conflict or some other failed pre-condition). A header X-Arango-Error-Codes is set, which contains a map of the error codes that occurred together with their multiplicities, as in: 1200:17,1205:10 which means that in 17 cases the error 1200 “revision conflict” and in 10 cases the error 1205 “illegal document handle” has happened. The error details are in the response body. | object |
| 500 | Default error response. | object |

##### ***DELETE***
**Summary:** Remove a document or documents (vertex or edge).

**Description:** Removes an existing document or documents and updates the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection from which to remove the document. | Yes | string |
| returnOld | query | Whether to return the old object. Default `false` | No | boolean |
| silent | query | Whether to return anything in the response body. Default `false` | No | boolean |
| ignoreRevs | query | Whether to ignore a revision match before delete. Default `true` | No | boolean |
| body | body | The JSON object/s to delete. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The remove call succeeded. For multiple docs, this is returned only if **ALL** documents were successfully removed. | string |
| 400 | Invalid request body/params. Response body contains the error details. | object |
| 404 | The specified collection does not exist. | object |
| 412 | One or more documents could not be removed (due to a conflict or some other failed pre-condition). A header X-Arango-Error-Codes is set, which contains a map of the error codes that occurred together with their multiplicities, as in: 1200:17,1205:10 which means that in 17 cases the error 1200 “revision conflict” and in 10 cases the error 1205 “illegal document handle” has happened. The error details are in the response body. | object |
| 500 | Default error response. | object |

##### ***PATCH***
**Summary:** Replace a document or documents (vertex or edge).

**Description:** Replaces an existing document or documents and updates the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection into which to replace the document. | Yes | string |
| returnNew | query | Whether to return the newly updated object. Default `false` | No | boolean |
| returnOld | query | Whether to return the old object. Default `false` | No | boolean |
| silent | query | Whether to return anything in the response body. Default `false` | No | boolean |
| ignoreRevs | query | Whether to ignore a revision match before update. Default `true` | No | boolean |
| keepNull | query | Whether to keep keys with null values. Default `true` | No | boolean |
| mergeObjects | query | Whether to merge objects instead of replacing them. Default `true` | No | boolean |
| body | body | The JSON object/s to persist. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The replace call succeeded. For multiple docs, this is returned only if **ALL** documents were successfully replaced. | string |
| 400 | Invalid request body/params. Response body contains the error details. | object |
| 404 | The specified collection does not exist. | object |
| 412 | One or more documents could not be replaced (due to a conflict or some other failed pre-condition). A header X-Arango-Error-Codes is set, which contains a map of the error codes that occurred together with their multiplicities, as in: 1200:17,1205:10 which means that in 17 cases the error 1200 “revision conflict” and in 10 cases the error 1205 “illegal document handle” has happened. The error details are in the response body. | object |
| 500 | Default error response. | object |

## Event

### /event/log
---
##### ***GET***
**Summary:** Get event logs (path param in query).

**Description:** Returns event logs for nodes matching the given path pattern.
Four parameters are especially important as they dictate the scope of documents to be picked for the log, as well as the structure of the final result set. These are:

1. **path:** Can have one of the following four patterns, each selecting a particular scope to scan. These are defined as follows:
    1. `/` - **The root path**. This tells the log builder to basically pick everything - the entire database for logging - every user-defined collection and every node (existing and deleted) therein.
    1. `/g/*` - **Named Graph**. A path that starts with `/g/` followed by a valid selector for named graphs within the database. The selector (`*`) can be any pattern supported by [minimatch](https://realguess.net/2014/07/05/extended-pattern-matching/) (extglob, globstar, brace expansion and any valid combinations thereof).
    1. `/c/*` - **Collection**. A path that starts with `/c/` followed by a valid selector for collections within the database. The selector (`*`) can be any pattern supported by minimatch.
    1. `/ng/*` - **Node Glob**. A path that starts with `/ng/` followed by a valid selector for node **ids** within the database. The selector (`*`) can be any pattern supported by minimatch.
    1. `/n/*` - **Node Brace**. A path that starts with `/n/` followed by a valid selector for node **ids** within the database. The selector (`*`) is restricted to [brace expansion patterns](https://www.npmjs.com/package/brace-expansion) only. This is much faster than a node glob scan, and should be the preferred node selection pattern wherever possible.

1. **groupBy:** If specified, must be one of `[collection, node, event]`. When not specified, the results are returned ungrouped, i.e. every individual event matching the given search parameters is returned as an individual record. When specified, events are grouped by either their corresponding _node collection_ or _node id_ or the _event type (created/updated/deleted)_.
1. **countsOnly:** Only works when `groupBy` is specified. When set to a truthy value, this will aggregate the total count of events within each group, rather than returning the grouped events themselves.
1. **sortType:** The sort order of records in the result set, sorted by `event.ctime` or aggregated `total`. For grouped, non-aggregated results, the sort order works on each group's respective contents. The groups themselves, when present, are always sorted in natural ascending order.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| since | query | The unix timestamp (sec) starting from which to return events. Precision: 10μs. Example: since=1547560124.43204 | No | number |
| until | query | The unix timestamp (sec) until which to return events. Precision: 10μs. Example: until=1547572124.23412 | No | number |
| skip | query | The number records to skip/omit from the result set, starting from the first. Falsey or missing implies none. | No | integer |
| limit | query | The number records to keep in the result set, starting from "skip"/0. Falsey or missing implies all. | No | integer |
| sortType | query | The sort order of records in the result set, sorted by `event.ctime` or aggregated `total`. | No | string |
| groupBy | query | The parameter on which to group records in the result set. | No | string |
| countsOnly | query | If "groupBy" is specified, this parameter determines whether to return aggregated event totals (countsOnly=true), or entire event lists per group (countsOnly=false). | No | boolean |
| path | query | The path pattern to pick nodes whose logs should be returned. | No | string |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The log was successfully generated. | string |
| 500 | The operation failed. | object |

##### ***POST***
**Summary:** Get event logs (path param in body).

**Description:** Returns event logs for nodes matching the given path pattern.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| since | query | The unix timestamp (sec) starting from which to return events. Precision: 10μs. Example: since=1547560124.43204 | No | number |
| until | query | The unix timestamp (sec) until which to return events. Precision: 10μs. Example: until=1547572124.23412 | No | number |
| skip | query | The number records to skip/omit from the result set, starting from the first. Falsey or missing implies none. | No | integer |
| limit | query | The number records to keep in the result set, starting from "skip"/0. Falsey or missing implies all. | No | integer |
| sortType | query | The sort order of records in the result set, sorted by `event.ctime` or aggregated `total`. | No | string |
| groupBy | query | The parameter on which to group records in the result set. | No | string |
| countsOnly | query | If "groupBy" is specified, this parameter determines whether to return aggregated event totals (countsOnly=true), or entire event lists per group (countsOnly=false). | No | boolean |
| body | body | The path pattern to pick nodes whose logs should be returned (e.g. `{"path": "/c/*raw_data*"}`). | No | object |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The log was successfully generated. | string |
| 500 | The operation failed. | object |
