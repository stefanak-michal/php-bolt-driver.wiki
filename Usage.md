### Description

This library is created as wrapper for bolt protocol, that means the methods are created exactly as protocol methods. Bolt protocol starts with methods handshake, version request and initialization. All this is executed with method `init`.

Query execution and fetching response is splitted to two methods. First method `run` is for sending queries. Output is meta informations. Second method `pull` is for fetching response from last executed query on database. Response from database **always contains n+1 rows** because last entry is meta informations. 

Awaiting response from last executed query can be discarded with method `discard`.

### Base code example

```php
<?php
// Create new Bolt instance
$bolt = new \Bolt\Bolt();
// Set Bolt protocol version if needed
$bolt->setProtocolVersions(4.1);
// Connect to database
$bolt->init('MyClient/1.0', 'username', 'password');

// Execute query
$res = $bolt->run('RETURN 1 AS num, 2 AS cnt');
// Pull records from last query
$rows = $bolt->pull();
```

### Timeout

Instantiation Bolt class has `$timeout` argument. This timeout is for established socket connection. To set up timeout for establishing socket connection itself you have to set ini directive `default_socket_timeout`.

### Available methods

| Method / Property | Description | Type | Parameters | Return |
| ------------- | -------------------------------------------------- | ------ | -------------------------------------------------- | -------------- |
| __construct | Bolt constructor | public | string $ip = '127.0.0.1'<br/>int $port = 7687<br/>int $timeout = 15 | Bolt |
| setProtocolVersions | Set allowed protocol versions for connection | public | int\|float\|string ...$v | Bolt |
| getProtocolVersion | Get used protocol version after successful connection | public | | float |
| setPackStreamVersion | Set PackStream version | public | int $version = 1 | Bolt |
| setScheme | Set connection scheme | public | string $scheme = 'basic' | Bolt |
| | | | | |
| hello | Connect to database | public | string $name<br/>string $user<br/>string $password<br/>array $routing = null | bool |
| run | Execute query | public | string $statement<br/>array $parameters = []<br/>array $extra = [] | array\|bool |
| pull | Fetch result from executed query | public | int $n = -1<br/>int $qid = -1 | array\|bool |
| discard | Discard result waiting for pull | public | int $n = -1<br/>int $qid = -1 | bool |
| begin | Start transaction | public | array $extra = [] | bool |
| commit | Commit transaction | public | | bool |
| rollback | Rollback transaction | public | | bool |
| reset | Send message to reset connection | public | | bool |
| | | | | |
| init | @see hello | | | |
| pullAll | @see pull | | | |
| discardAll | @see discard | | | |
| | | | | |
| error | Internal method to whether invoke Exception or call errorHandler | public static | string $msg, string $code = '' | |
| $errorHandler | Custom error handler instead of throwing Exceptions | public static | callable (string message, string code) | |
| $debug | Print binary communication (as hex) | public static | bool | |

_Because methods are specified by bolt protocol specification, more informations about methods and parameters can be found at [bolt protocol documentation](https://7687.org/bolt/bolt-protocol-message-specification-4.html)._

### Autoload

Directory `src` contains autoload file which accept only Bolt library namespaces. Main Bolt namespace points to this directory. If you have installed this project with composer, you have to load `vendor/autoload.php`.
