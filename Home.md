**FastoNoSQL** it is GUI platform for NoSQL databases. Currently supported next databases:
* [Redis](http://redis.io)
* [Memcached](http://memcached.org)
* [SSDB](http://ssdb.io)
* [LevelDB](http://leveldb.org)
* [RocksDB](http://rocksdb.org)
* [UnQLite](http://unqlite.org)
* [LMDB](http://symas.com/mdb)
* [UpscaleDB](https://upscaledb.com)
* [ForestDB](http://forestdb.org)

All this databases can be divided into 2 groups:
### Server side: 
* [Redis](http://redis.io)
* [Memcached](http://memcached.org)
* [SSDB](http://ssdb.io)
* [UpscaleDB](https://upscaledb.com)
### Local storage:
* [LevelDB](http://leveldb.org)
* [RocksDB](http://rocksdb.org)
* [UnQLite](http://unqlite.org)
* [LMDB](http://symas.com/mdb)
* [ForestDB](http://forestdb.org)

### For all this databases we support base amount of commands:
* **SET** - Set the value of a key, example: `SET test value`
* **GET** - Get the value of a key, example: `GET test`
* **DEL** - Delete key, example: `DEL test`
* **RENAME** - Rename a key `RENAME test test2`
* **DBKCOUNT** - Return the number of keys in the selected database `DBKCOUNT`
* **KEYS** - Find all keys matching the given limits `KEYS a z 100`
* **SCAN** - Incrementally iterate the keys space `SCAN 0`
* **FLUSHDB** - Remove all keys from the current database `FLUSHDB`

### Short example:
`SET test value` => OK
`GET test` => value
`RENAME test test2` => OK
`GET test2` => value
`SET test3 value3` => OK
`GET test3` => value3
`DBKCOUNT` => 2
`KEYS a z 100` => test2\ntest3
`SCAN 0` => test2\ntest3
`DEL test2` => 1
`FLUSHDB` => OK

## Short database description:
* [Redis](http://redis.io)
