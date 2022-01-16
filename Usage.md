### Description

This library is created as wrapper for bolt protocol, that means the methods are created exactly as protocol methods (messages). Main Bolt class serves as Factory design patters and it returns instance of protocol class by used bolt version. Query execution and fetching response is splitted into two methods. First method `run` is for sending queries. Second method `pull` is for fetching response from last executed query on database.

### Base code example

```php
<?php
// Create new Bolt instance
$bolt = new \Bolt\Bolt( new \Bolt\connection\StreamSocket() );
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
| run | Execute query. Response from database are meta informations. | public | string $statement<br/>array $parameters = []<br/>array [$extra](Extra-argument) = [] | array |
| pull | Fetch result from executed query. Response from database **always contains n+1 rows** because last entry are meta informations. | public | array [$extra](Extra-argument) = [] | array |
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

_Some of the methods returns empty array on success because there is no metadata response which can change in future. If method isn't successful it throws exception._

_Method arguments can vary by bolt version. More informations about methods and their parameters can be found at https://7687.org/ ._

### Autoload

Directory `src` contains autoload file which accept only Bolt library namespaces. Main Bolt namespace points to this directory. If you have installed this project with composer, you have to load `vendor/autoload.php`.

### Implementation example

This class can be a good starting point for your project and for better understanding how bolt communication works.

```php
<?php

use Bolt\Bolt;
use Bolt\protocol\AProtocol;

/**
 * Class for Neo4j bolt driver
 */
class Neo4j
{
    /**
     * @var AProtocol
     */
    private static $protocol;

    /**
     * @var array
     */
    private static $stats;

    /**
     * @var callable (string $query, array $params = [], int $executionTime = 0)
     */
    public static $logHandler;

    /**
     * @var callable (Exception $e)
     */
    public static $errorHandler;

    /**
     * Get connection protocol for bolt communication
     * @return AProtocol
     */
    protected static function getProtocol(): AProtocol
    {
        if (!(self::$protocol instanceof AProtocol)) {
            try {
                $conn = new \Bolt\connection\Socket($GLOBALS['_ENV']['neo4j_ip'] ?? '127.0.0.1', $GLOBALS['_ENV']['neo4j_port'] ?? 7687);
                $bolt = new Bolt($conn);
                self::$protocol = $bolt->build();
                self::$protocol->hello(\Bolt\helpers\Auth::basic($GLOBALS['_ENV']['neo4j_user'], $GLOBALS['_ENV']['neo4j_pwd']));

                register_shutdown_function(function () {
                    try {
                        if (method_exists(self::$protocol, 'goodbye'))
                            self::$protocol->goodbye();
                    } catch (Exception $e) {
                    }
                });
            } catch (Exception $e) {
                self::handleException($e);
            }
        }

        return self::$protocol;
    }

    /**
     * Return full output
     * @param string $query
     * @param array $params
     * @return array
     */
    public static function query(string $query, array $params = []): array
    {
        self::checkParams($params);
        self::updateQueryParameters($query, $params);

        $run = $all = null;
        try {
            $run = self::getProtocol()->run($query, $params);
            $all = self::getProtocol()->pull();
        } catch (Exception $e) {
            self::handleException($e);
        }
        $last = array_pop($all);

        self::$stats = $last['stats'] ?? [];
        self::$stats['rows'] = count($all);

        if (is_callable(self::$logHandler)) {
            call_user_func(self::$logHandler, $query, $params, $run['t_first'] + $last['t_last']);
        }

        return !empty($all) ? array_map(function ($element) use ($run) {
            return array_combine($run['fields'], $element);
        }, $all) : [];
    }


    /**
     * Check and update query parameters
     * @param array $params
     */
    private static function checkParams(array &$params)
    {
        foreach ($params as &$param) {
            if (is_array($param)) {
                self::checkParams($param);
            } elseif (is_string($param)) {
                if (strlen($param) == 0) {
                    $param = null;
                    continue;
                }

                $tmp = filter_var($param, FILTER_VALIDATE_INT, ['flags' => null]);
                if ($tmp !== false) {
                    $param = $tmp;
                    continue;
                }

                $tmp = filter_var($param, FILTER_VALIDATE_FLOAT);
                if ($tmp !== false) {
                    $param = $tmp;
                    continue;
                }
            }
        }
    }

    /**
     * From neo4j version 4 query parameters changed
     * @param string $query
     * @param array $params
     * @return void
     */
    private static function updateQueryParameters(string &$query, array $params)
    {
        if (version_compare(self::getProtocol()->getVersion(), 4, '>=')) {
            $query = str_replace(
                array_map(function ($a) {
                    return '{' . $a . '}';
                }, array_keys($params)),
                array_map(function ($a) {
                    return '$' . $a;
                }, array_keys($params)),
                $query
            );
        } else {
            $query = str_replace(
                array_map(function ($a) {
                    return '$' . $a;
                }, array_keys($params)),
                array_map(function ($a) {
                    return '{' . $a . '}';
                }, array_keys($params)),
                $query
            );
        }
    }

    /**
     * Get first value from first row
     * @param string $query
     * @param array $params
     * @return mixed
     */
    public static function queryFirstField(string $query, array $params = [])
    {
        $data = self::query($query, $params);
        if (empty($data)) {
            return null;
        }
        return reset($data[0]);
    }

    /**
     * Get first values from all rows
     * @param string $query
     * @param array $params
     * @return array
     */
    public static function queryFirstColumn(string $query, array $params = []): array
    {
        $data = self::query($query, $params);
        if (empty($data)) {
            return [];
        }
        $key = key($data[0]);
        return array_map(function ($element) use ($key) {
            return $element[$key];
        }, $data);
    }

    /**
     * Start transaction
     * @return bool
     */
    public static function begin(): bool
    {
        try {
            self::getProtocol()->begin();
            if (is_callable(self::$logHandler)) {
                call_user_func(self::$logHandler, 'BEGIN TRANSACTION');
            }
            return true;
        } catch (Exception $e) {
            self::handleException($e);
        }
        return false;
    }

    /**
     * Commit transaction
     * @return bool
     */
    public static function commit(): bool
    {
        try {
            self::getProtocol()->commit();
            if (is_callable(self::$logHandler)) {
                call_user_func(self::$logHandler, 'COMMIT TRANSACTION');
            }
            return true;
        } catch (Exception $e) {
            self::handleException($e);
        }
        return false;
    }

    /**
     * Rollback transaction
     * @return bool
     */
    public static function rollback(): bool
    {
        try {
            self::getProtocol()->rollback();
            if (is_callable(self::$logHandler)) {
                call_user_func(self::$logHandler, 'ROLLBACK TRANSACTION');
            }
            return true;
        } catch (Exception $e) {
            self::handleException($e);
        }
        return false;
    }

    /**
     * Return statistic info from last executed query
     *
     * Possible keys:
     * <pre>
     * nodes-created
     * nodes-deleted
     * properties-set
     * relationships-created
     * relationship-deleted
     * labels-added
     * labels-removed
     * indexes-added
     * indexes-removed
     * constraints-added
     * constraints-removed
     * </pre>
     *
     * @param string $key
     * @return int
     */
    public static function statistic(string $key): int
    {
        return intval(self::$stats[$key] ?? 0);
    }

    /**
     * @param Exception $e
     */
    private static function handleException(Exception $e)
    {
        if (is_callable(self::$errorHandler)) {
            call_user_func(self::$errorHandler, $e);
            return;
        }

        trigger_error('Database error occured: ' . $e->getMessage() . ' ' . $e->getCode(), E_USER_ERROR);
    }

}
```
