# Arolsen Archives Collections - Postman

Unofficial Postman collection for the JSON web service behind the [Arolsen Archives online collections](https://collections.arolsen-archives.org/en/search) (Nazi persecution records: camp registers, deportation lists, post-war DP and emigration files, Central Name Index).

Found by reading the site's own front-end calls, December 2026. Undocumented, so it may change. No key needed.

## Import
In Postman: **Import > Link** and paste
`https://raw.githubusercontent.com/mikeyeves/Arolsen-Archives-Postman/main/Arolsen_Archives_Collections.postman_collection.json`

## How search works
The search is **stateful**:
1. `BuildQueryGlobalForAngular` stores your query on the server under `uniqueId` (any GUID) and a session cookie.
2. `GetCount` and `GetPersonList` read it back (1,000 rows per page; `rowNum` 0, 1000, 2000...).

Keep Postman's cookie jar on and reuse the same `unique_id` within one search. Without the cookie, `GetPersonList` returns `{"d":[]}`.

Every response is wrapped in `{"d": ...}`. `GetFileByObj` gives the document's image URLs (written with backslashes after `https:`; replace them with `//`).

| Folder | Requests |
|---|---|
| 1 Search (stateful) | Build query, count people, count topics, person list, topic list |
| 2 Documents and images | Images for a document, documents in a unit, unit count |
| 3 Archive tree | Child units of a node |
| 4 Website links | Search page, document page |

Tested 2 Dec 2026: Einig 111 people, Hausman 3,051, Genadinik 9.

## Please be polite
These records concern victims of Nazi persecution. Follow Arolsen's terms of use and data-protection rules, send one request at a time, and cite the Arolsen Archives.

Not affiliated with the Arolsen Archives.
