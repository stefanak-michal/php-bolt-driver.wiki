Tested on Neo4j (3.5.7) instance running on same PC as PHP (7.1)

- HTTP API request performed on ```http://localhost:7474``` with standard cURL
- Measured in msec

| Cypher query | HTTP API | Bolt socket |
|---|---|---|
| ```RETURN 1 AS num, 2 AS cnt``` | 240 | 3 |
| ```CREATE (a:Test) RETURN a, ID(a)``` | 246 | 3 |
| ```MATCH (a:Test) WHERE ID(a) = {a} DELETE a``` | 324 | 4 |
