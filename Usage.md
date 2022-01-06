### Description

This library is created as wrapper for bolt protocol, that means the methods are created exactly as protocol methods (messages). Bolt protocol starts with handshake, version request and initialization. 

Main Bolt class serves as Factory design patters and it returns instance of protocol class by used bolt version.

Query execution and fetching response is splitted to two methods. First method `run` is for sending queries. Output is meta informations. Second method `pull` is for fetching response from last executed query on database. Response from database **always contains n+1 rows** because last entry is meta informations. 

Awaiting response from last executed query can be discarded with method `discard`.

### Base code example

```php
<?php
// Create new Bolt instance
$bolt = new \Bolt\Bolt(new \Bolt\connection\StreamSocket());
// Build and get protocol instance
$protocol = $bolt->build();
// Login to database
$protocol->hello( \Bolt\helpers\Auth::basic('neo4j', 'neo4j') );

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
| run | Execute query | public | string $statement<br/>array $parameters = []<br/>array [$extra](Extra-argument) = [] | array |
| pull | Fetch result from executed query | public | array [$extra](Extra-argument) = [] | array |
| discard | Discard result waiting for pull | public | array [$extra](Extra-argument) = [] | array |
| begin | Start transaction | public | array [$extra](Extra-argument) = [] | array |
| commit | Commit transaction | public | | array |
| rollback | Rollback transaction | public | | array |
| reset | Send message to reset connection | public | | array |
| getVersion | Get used version | public | | string |
| | | | | |
| init | @see hello | | | |
| pullAll | @see pull | | | |
| discardAll | @see discard | | | |

_Some of the methods returns empty array on success because there is no metadata response. If method isn't successful it throws exception._

_Method arguments can vary by bolt version. More informations about methods and parameters can be found at https://7687.org/ ._

### Autoload

Directory `src` contains autoload file which accept only Bolt library namespaces. Main Bolt namespace points to this directory. If you have installed this project with composer, you have to load `vendor/autoload.php`.
