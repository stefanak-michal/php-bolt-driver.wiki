Methods **RUN** and **BEGIN** described in [[Usage]] accepts argument `$extra`. This argument can contain any of key-value from table below. This $extra argument was extended during Neo4j development period which means, not all are supported on older versions. Table is updated by latest version.

| Key | Type | Description |
| --- | --- | --- |
| bookmarks | array | is a list of strings containg some kind of bookmark identification e.g [“neo4j-bookmark-transaction:1”, “neo4j-bookmark-transaction:2”] |
| tx_timeout | integer | is an integer in that specifies a transaction timeout in ms. |
| tx_metadata | array | is a dictionary that can contain some metadata information, mainly used for logging. |
| mode | string | specifies what kind of server the RUN message is targeting. For write access use "w" and for read access use "r". Defaults to write access if no mode is sent. |
| db | string | specifies the database name for multi-database to select where the transaction takes place. If no db is sent or empty string it implies that it is the default database. |

_You can read more about extra parameter on https://7687.org/ because it depends on version._