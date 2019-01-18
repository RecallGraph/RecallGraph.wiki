evstore
=======
A git-inspired event store for ArangoDB (Foxx microservice)

**Version:** 0.0.1

**License:** Apache-2.0

### /document/{collection}
---
##### ***POST***
**Summary:** Create a document (vertex or edge).

**Description:** Creates a new document and adds it to the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection into which to add the document. | Yes | string |
| returnNew | query | Whether to return the newly created object. | No | boolean |
| silent | query | Whether to return anything in the response body. | No | boolean |
| body | body | The JSON object/s to persist. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The create call succeeded. | string |
| 404 | The collection specified does not exist. | object |
| 409 | The specified key already exists. | object |
| 500 | The transaction failed. | object |

##### ***PUT***
**Summary:** Replace a document or documents (vertex or edge).

**Description:** Replaces an existing document or documents and updates the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection into which to replace the document. | Yes | string |
| returnNew | query | Whether to return the newly updated object. | No | boolean |
| returnOld | query | Whether to return the old object. | No | boolean |
| silent | query | Whether to return anything in the response body. | No | boolean |
| body | body | The JSON object/s to persist. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The replace call succeeded. | string |
| 404 | The collection/document specified does not exist. | object |
| 500 | The transaction failed. | object |

##### ***DELETE***
**Summary:** Remove a document or documents (vertex or edge).

**Description:** Removes an existing document or documents and updates the tracking index.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| collection | path | The collection from which to remove the document. | Yes | string |
| returnOld | query | Whether to return the old object. | No | boolean |
| silent | query | Whether to return anything in the response body. | No | boolean |
| body | body | The JSON object/s to delete. | No |  |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The replace call succeeded. | string |
| 404 | The collection/document specified does not exist. | object |
| 500 | The transaction failed. | object |

### /event/log
---
##### ***GET***
**Summary:** Get event logs (path param in query).

**Description:** Returns event logs for nodes matching the given path pattern.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| since | query | The unix timestamp (sec) starting from which to return events. Precision: 10μs. Example: since=1547560124.43204 | No | number |
| until | query | The unix timestamp (sec) until which to return events. Precision: 10μs. Example: since=1547560124.43204 | No | number |
| skip | query | The number records to skip/omit from the result set, starting from the first. Falsey or missing implies none. | No | integer |
| limit | query | The number records to keep in the result set, starting from "skip"/0. Falsey or missing implies all. | No | integer |
| sortType | query | The sort order of records in the result set, sorted by "event.ctime" or aggregated "total". For grouped, non-aggregated results, the sort order works on each group's respective contents. The groups themselves, when present, are always sorted in natural ascending order. | No | string |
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
| until | query | The unix timestamp (sec) until which to return events. Precision: 10μs. Example: since=1547560124.43204 | No | number |
| skip | query | The number records to skip/omit from the result set, starting from the first. Falsey or missing implies none. | No | integer |
| limit | query | The number records to keep in the result set, starting from "skip"/0. Falsey or missing implies all. | No | integer |
| sortType | query | The sort order of records in the result set, sorted by "event.ctime" or aggregated "total". For grouped, non-aggregated results, the sort order works on each group's respective contents. The groups themselves, when present, are always sorted in natural ascending order. | No | string |
| groupBy | query | The parameter on which to group records in the result set. | No | string |
| countsOnly | query | If "groupBy" is specified, this parameter determines whether to return aggregated event totals (countsOnly=true), or entire event lists per group (countsOnly=false). | No | boolean |
| body | body | The path pattern to pick nodes whose logs should be returned. | No | object |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | The log was successfully generated. | string |
| 500 | The operation failed. | object |
