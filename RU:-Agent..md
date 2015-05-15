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
####Где

`-l [ --log ] arg` Список файлов для логирования. Файлов может быть несколько. Для вывода лога в консоль используется символ `-` (минус).

`-L [ --log-level ] arg` Уровень логирования. Уровней несколько: zero, error, warning, info и debug. Показывает минимальный уровень для вывода в лог. По-умолчанию используется уровень info. Это значит, что будут выводится все info, error и warning, но не будет debug. zero - уровень, который отключит вывод логов. 

`-s [ --server ] arg` Серверная точка, которую необходимо открыть. Точек может быть несколько. Могут быть как TCP, так и UNIX сокеты. Формат для TCP: `ipaddress:port`, формат для UNIX сокетов `/path/to/file`. Например `-s 0.0.0.0:12345 -s /home/data/f.sock -s :::12346` откроет 3 сервера; 2 TCP и один файловый. 

`-i [ --io-pool-size ] arg` Количество потоков для обработки операций IO. Прием запросов от клиентов, запись ответов клиентам, таймеры.

`-r [ --rpc-pool-size ] arg` Количество потоков для обработки RPC вызовов клиентов. 

`-o [ --only-pool ]`  Говорит агенту, что обработка IO операций и RPC вызовов должна происходить в одном диспетчере. Если установлен этот флаг, параметр `--rpc-pool-size` игнорируется. 

`-S [ --script ] arg` Скрипт конфигурации агента. Скрипт представляет собой lua скрипт, который содержит необходимые инструкции для конфигурации. 

`-k [ --key ] arg` Способ простой базовой аутентификации клиентов. параметр задает список пар id:ключ, которые будут требоваться с клиентов. Если есть этот параметр, соединение без ключа/пароля будет невозможно. 