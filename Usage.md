### Description

This library is created as wrapper for bolt protocol, that means the methods are created exactly as protocol methods (messages). Main Bolt class serves as Factory design patters and it returns instance of protocol class by used bolt version. Query execution and fetching response is splitted into two methods. First method `run` is for sending queries. Second method `pull` is for fetching response from last executed query on database.

If you need simple class to cover basic functionality you can check it here: [neo4j-bolt-wrapper](https://packagist.org/packages/stefanak-michal/neo4j-bolt-wrapper)

### Autoload

Directory `src` contains autoload file which accept only Bolt library namespaces. Main Bolt namespace points to this directory. If you have installed this project with composer, you have to load `vendor/autoload.php`.

### Base code example

```php
<?php
// Create new Bolt instance
$bolt = new \Bolt\Bolt(new \Bolt\connection\StreamSocket());
// Build and get protocol instance
$protocol = $bolt->build();
// Login to database
$protocol->hello(\Bolt\helpers\Auth::basic('neo4j', 'neo4j'));
// Execute query
$stats = $protocol->run('RETURN 1 AS num, 2 AS cnt');
// Pull records from last query
$rows = $protocol->pull();
```

### Available methods

**Bolt class**

| Method / Property | Description | Type | Parameters | Return |
| ------------- | -------------------------------------------------- | ------ | -------------------------------------------------- | -------------- |
| __construct | Bolt constructor | public | [IConnection $connection](Connection) | Bolt |
| setProtocolVersions | Set allowed protocol versions for connection | public | int\|float\|string ...$v | Bolt |
| setPackStreamVersion | Set PackStream version | public | int $version = 1 | Bolt |
| build | Create protocol instance. Method creates connection, executes handshake and do a version request. | public | | AProtocol |
| $debug | Print binary communication (as hex) | public static | bool | |

**Protocol class**

| Method / Property | Description | Type | Parameters | Return |
| ------------- | -------------------------------------------------- | ------ | -------------------------------------------------- | -------------- |
| hello | Connect to database (you can use helper to provide required extra argument) | public | array [$extra](Extra-argument) | array |
| run | Execute query. Response from database are meta informations. | public | string $statement<br/>array $parameters = []<br/>array [$extra](Extra-argument) = [] | array |
| pull | Fetch result from executed query. Response from database **always contains n+1 rows** because last entry are meta informations. | public | array [$extra](Extra-argument) = [] | array |
| discard | Discard result waiting for pull | public | array [$extra](Extra-argument) = [] | array |
| begin | Start transaction | public | array [$extra](Extra-argument) = [] | array |
| commit | Commit transaction | public | | array |
| rollback | Rollback transaction | public | | array |
| reset | Send message to reset connection | public | | array |
| getVersion | Get used version | public | | string |
| fetchPipelineResponse | Get waiting responses from server | public | | string |
| | | | | |
| init | @see hello | | | |
| pullAll | @see pull | | | |
| discardAll | @see discard | | | |

_Some of the methods returns empty array on success because there is no metadata response which can change in future. If method isn't successful it throws exception._

_Method arguments can vary by bolt version. More informations about methods and their parameters can be found at https://www.neo4j.com/docs/bolt/current/ ._

### Pipelining

Methods run, pull, discard, begin, commit, rollback and reset have also pipeline version which is prefixed with `_` (ex. `_run()`). When you pipeline message, response from server is not consumed immediatelly. It awaits in server output buffer to be consumed. When you want to consume waiting responses you can use method `fetchPipelineResponse`.

If pipelined message failed or it was ignored you will get MessageException or IgnoredException instances as response.

### Server state

Server state is not available from server but we assume it. Library contains `\Bolt\helpers\ServerState` and you can get used instance of this class with `$bolt->serverState` (after you call `build()`) or `$protocol->serverState`. 

If assumed server state is different than expected class does not throw exception. This logic is silent but you can change it and if you would like to implement own logic when assumed server state is different than expected you can assign callable into class property `$serverState->expectedServerStateMismatchCallback`.
