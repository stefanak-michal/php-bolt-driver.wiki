Throwing exceptions is default behaviour. 

You can assign own callable error handler to ```\Bolt\Bolt::$errorHandler```. It's called on error instead of throwing exception and therefore methods (init, run, pullAll, ...) will return false.

Custom error handler is invoked with two arguments:
- message (string)
- code (string) - Neo4j query error code