## [Memcached](http://memcached.org) database:
### Driver library: [libmemcached](https://github.com/fastogt/libmemcached)
Memcached server have 2 type of remote connection, with SASL(Secure connection) or without(Direct remote connection). 

### Direct connection without SASL:
For direct remote connection you should specify host and port.

![](https://fastonosql.com/images/common/windows/memc_without_sasl.png)

### Direct connection with SASL:
For direct remote connection with SASL you should specify host and port like in previous example, but also should be entered user name and password.

![](https://fastonosql.com/images/common/windows/memc_with_sasl.png)

When all fields entered you can test your connection via test button.

![](https://fastonosql.com/images/common/windows/test_btn_suc.png)