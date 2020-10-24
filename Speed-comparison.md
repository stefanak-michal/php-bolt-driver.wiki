Tested on Neo4j (3.5.7) instance running on same PC as PHP (7.1)

- HTTP API request performed on ```http://localhost:7474``` with standard cURL
- Measured in msec

| Cypher query | HTTP API | Bolt socket |
|---|---|---|
| ```RETURN 1 AS num, 2 AS cnt``` | 240 | 3 |
| ```CREATE (a:Test) RETURN a, ID(a)``` | 246 | 3 |
| ```MATCH (a:Test) WHERE ID(a) = {a} DELETE a``` | 324 | 4 |

<br/><br/>

### Showcase from real project

- Theory is always nice, but I'll show you real usage
- This showcase was copied from real project debug console using this library, which run on Virtual Server with 2 CPU, 4GB RAM, CentOS 7, Neo4j 4.1 and PHP 7.4

| N. | query                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | params                                    | stats             | time (ms) |
|----|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|-------------------|-----------|
| 1 | MATCH (e:Employee { status: $s })<br/>OPTIONAL MATCH (s:Employee)-[r:SUPERIOR]->(e)<br/>OPTIONAL MATCH (d:Employee)-[:DEPUTY]->(e)<br/>RETURN e {id: ID(e), superior: ID(s), deputy: ID(d), from: r.from, to: r.to, .*} | [s] => 1 | rows: 137 | 6 |
| 2 | MATCH (e:Employee)<br/>WHERE ID(e) = $e<br/>SET e.language = $lang | [e] => 548<br/> [lang] => sk | properties-set: 1 | 1 |
| 3 | MATCH (e:Employee)-[:CREATED]->(:RightRequest)-[:APPLY]->(r:Right)<br/>WHERE ID(e) = $id<br/>OPTIONAL MATCH p=(:Right)-[:CHILD*0..]->(r)<br/>RETURN nodes(p) AS n, [node IN nodes(p) \| ID(node)] as ids<br/>ORDER BY length(p) DESC | [id] => 548 | rows: 6 | 3 |
| 4 | MATCH (a:Employee)-[:CREATED]->(rr:RightRequest)-[:APPLY]->(r:Right)<br/>WHERE ID(a) = $a<br/>OPTIONAL MATCH (p:Right)-[:CHILD]->(r)<br/>OPTIONAL MATCH (rr)-[s:SCHEDULE]->(r)<br/>OPTIONAL MATCH (b:Employee)-[:APPROVED]->(rr)<br/>OPTIONAL MATCH (rr)-[:HAS]->(n:Notes)<br/>WITH DISTINCT r AS r, collect(s {.\*}) AS s, collect(ID(b)) as b, ID(p) AS p, rr, count(n) AS notes<br/>RETURN r { id: ID(r), rr: ID(rr), schedule: s, parent: p, status: rr.status, reason: rr.reason, approved: b, noteCount: notes, .* } | [a] => 548<br/> [r] => -1 | rows: 5 | 4 |
| 5 | MATCH (r:Right)-[:HAS]->(f:Field)<br/>WHERE ID(r) IN $ids<br/>RETURN f { id: ID(f), right: ID(r), .* } | [ids] => [129, 151, 598, 1053, 1054] | rows: 4 | 2 |
| 6 | MATCH (e:Employee)-[:APPROVER]->(r:Right)<br/>WHERE ID(e) = $id<br/>RETURN r {id: ID(r), .*}<br/>ORDER BY r.sort | [id] => 548 | | 1 |
| 7 | MATCH (s:Employee)-[:SUPERIOR]->(e:Employee { status: $s1 })-[:CREATED]->(rr:RightRequest { status: $s2 })-[:APPLY]->(r:Right)<br/>WHERE ID(s) = $id AND NOT (s)-[:APPROVED]->(rr)<br/>RETURN ID(e) AS id, COUNT(e) AS cnt | [id] => 548<br/> [s2] => 0<br/> [s1] => 1 | | 2 |
| 8 | MATCH (a:Employee)<-[:TARGET_SUPERIOR]-(r:PossibleSuperior { status: $s1 })-[:TARGET_EMPLOYEE]->(b:Employee { status: $s2 }), (f)-[:CREATED]->(r)<br/>WHERE ID(a) = $id AND (a) <> (f)<br/>RETURN r { id: ID(r), author: ID(f), employee: ID(b), superior: ID(a) } | [id] => 548<br/> [s1] => 0<br/> [s2] => 1 | | 2 |
| 9 | MATCH (e:Employee)-[:MANAGER]->(r:Right)<br/>WHERE ID(e) = $id<br/>RETURN r {id: ID(r), .*}<br/>ORDER BY r.sort | [id] => 548 | rows: 11 | 1 |
| 10 | MATCH (e:Employee)-[:CREATED]->(rr:RightRequest)-[:APPLY]->(r:Right)<-[:MANAGER]-(m:Employee)<br/>WHERE ID(m) = $id AND rr.status IN $s<br/>RETURN rr { id: ID(rr), employee: ID(e), right: ID(r), status: rr.status, reason: rr.reason, name: r.name } | [id] => 548<br/> [s] => [1, 4] | rows: 4 | 5 |
| | | | | 27 |

_I'm sorry if this table contains errors in queries. I had to manually process the data to fit them into the table._
