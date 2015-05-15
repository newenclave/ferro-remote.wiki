Агент - _пока только_ серврная часть проекта. Задача агента предоставлять [сервисы](https://github.com/newenclave/ferro-remote/wiki/RU:-Description.) для клиента. Агент работает на строне системы под управлением linux, например, таких как [virt2real](http://virt2real.ru/) или [raspberrypi](https://www.raspberrypi.org/). 

## Запуск

_Пока агент не умеет работать в качестве демона_

`ferro_remote_agent --help ` покажет доступные опции командной строки.

```
  -? [ --help ]              help message
  -l [ --log ] arg           files for log output; use '-' for stdout
  -L [ --log-level ] arg     Loglevel: zero, error, warning, info[default], 
                             debug
  -s [ --server ] arg        endpoint name; <tcp address>:<port> or <file name>
  -i [ --io-pool-size ] arg  threads for io operations; default = 1
  -r [ --rpc-pool-size ] arg threads for rpc calls; default = 1
  -o [ --only-pool ]         use io pool for io operations and rpc calls
  -S [ --script ] arg        lua script for configure server
  -k [ --key ] arg           format is: key=id:key; key will use for client 
                             with this id; or key=key for key for any 
                             connections
```