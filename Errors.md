Throwing exceptions is default behaviour. Library has few own different types of Exceptions.

### ConnectException

Any problem with socket connection.

### MessageException

Any problem with sending or receiving bolt messages over connection.

### PackException

Any problem with packing data to be sended as message over connection.

### UnpackException

Any problem with unpacking data received as message over connection.

### IgnoredException

When server response with IGNORED message, this exception is thrown.