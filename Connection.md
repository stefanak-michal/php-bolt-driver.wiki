Bolt class constructor accepts connection argument. This argument has to be instance of class which implements IConnection interface. Currently exists two predefined classes **Socket** and **StreamSocket**.

_There is no exact analysis which one is better (or faster). First was created **Socket** and after requirement to accept TLS I've made **StreamSocket**._

### Constructor

IConnection interface contains constructor with following arguments:

| Type | Variable | Default |
| --- | --- | --- |
| string | $ip | 127.0.0.1 |
| int | $port | 7687 |
| int | $timeout | 15 |

### \Bolt\connection\Socket

This class use php extension sockets. More informations here: [https://www.php.net/manual/en/book.sockets.php](https://www.php.net/manual/en/book.sockets.php)

### \Bolt\connection\StreamSocket

This class use php stream functions. Which is a part of php and there is no extensions needed. More informations here: [https://www.php.net/manual/en/ref.stream.php](https://www.php.net/manual/en/ref.stream.php)

StreamSocket besides of implemented methods from interface has method to configure SSL. This method accept array by php specification available here: [https://www.php.net/manual/en/context.ssl.php](https://www.php.net/manual/en/context.ssl.php).
If you want to use it, you have to enable openssl php extension.

To connect with **Neo4j Aura**:

```php
//url without neo4j+s protocol
$conn = new \Bolt\connection\StreamSocket('helloworld.databases.neo4j.io');
// https://www.php.net/manual/en/context.ssl.php
$conn->setSslContextOptions([
    'verify_peer' => true
]);
$bolt = new \Bolt\Bolt($conn);
```

Example on localhost database with self-signed certificate:

```php
$conn = new \Bolt\connection\StreamSocket();
// https://www.php.net/manual/en/context.ssl.php
$conn->setSslContextOptions([
    'local_cert'=> 'd:\www\bolt\cert\public_cert.pem',
    'local_pk' => 'd:\www\bolt\cert\private_key.pem',
    'passphrase' => 'password',
    'allow_self_signed' => true,
    'verify_peer' => false,
    'verify_peer_name' => false
]);
$bolt = new \Bolt\Bolt($conn);
```

### Timeout

Connection class constructor contains `$timeout` argument. This timeout is for established socket connection. To set up timeout for establishing socket connection itself you have to set ini directive `default_socket_timeout`. 

_Setting up ini directive isn't part of connection class because function `ini_set` can be disabled on production environments for security reasons._


### Info

Also you can create your own connection class implementing IConnection interface.
