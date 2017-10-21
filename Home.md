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

## [Redis](http://redis.io) database:
Redis server can handle 2 type of connection via unix socket(redis-server and client placed in same machine) and remote socket (redis-server and client placed on different machines, or in same but via tcp stack connection).
For Redis we using [hiredis](https://github.com/redis/hiredis).
### Unix socket connection:
If you want to connect into unix socket you should specify path to it in **Unix socket path** field.
![](https://fastonosql.com/images/common/windows/redis_unix_socket.png)

### Direct connection:
For direct remote connection you should specify select remote radio box and specify host and port.
![](https://fastonosql.com/images/common/windows/redislabs_connection.png)

### SSH connection:
Database path in example below used remote `localhost` but can be other address, for example when you connected via ssh from remote server into private ip which visible only from it(ssh server).
In SSH Address field you should specify ssh address of server for example `example.com` or visible ip address, in other fields specified ssh connection method can be: 
* `Password` also should be entered user name and password
* `Public/Private key` should be username

![](https://fastonosql.com/images/common/windows/ssh.png)

### TLS/SSL connection:
If you have secure redis server like azure, you should check SSL checkbox and input host address and secure port.

![](https://fastonosql.com/images/common/windows/azure.png)

When all of fields entered you can test your connection via test button.

![](https://fastonosql.com/images/common/windows/test_btn_suc.png)

## [Memcached](http://memcached.org) database:
Memcached server have 2 type remote connection, with SASL(Secure connection) or without(Direct remote connection).

### Direct connection without SASL:
For direct remote connection you should specify host and port.

![](https://fastonosql.com/images/common/windows/memc_without_sasl.png)

### Direct connection with SASL:
For direct remote connection with SASL you should specify host and port like in previous example, but also should be entered user name and password.

![](https://fastonosql.com/images/common/windows/memc_with_sasl.png)

### For all this databases we support base amount of commands:
* **SET** - Set the value of a key, example: `SET test value`
* **GET** - Get the value of a key, example: `GET test`
* **DEL** - Delete key, example: `DEL test`
* **RENAME** - Rename a key `RENAME test test2`
* **DBKCOUNT** - Return the number of keys in the selected database `DBKCOUNT`
* **KEYS** - Find all keys matching the given limits `KEYS a z 100` (for Redis: `KEYS *`)
* **SCAN** - Incrementally iterate the keys space `SCAN 0`
* **FLUSHDB** - Remove all keys from the current database `FLUSHDB`

### Short example:
`SET test value` => `OK`<br/>
`GET test` => `value`<br/>
`RENAME test test2` => `OK`<br/>
`GET test2` => `value`<br/>
`SET test3 value3` => `OK`<br/>
`GET test3` => `value3`<br/>
`DBKCOUNT` => `2`<br/>
`KEYS a z 100` => `test2\ntest3`<br/>
`SCAN 0` => `test2\ntest3`<br/>
`DEL test2` => `1`<br/>
`FLUSHDB` => `OK`<br/>

![](https://fastonosql.com/images/common/windows/short_example.png)