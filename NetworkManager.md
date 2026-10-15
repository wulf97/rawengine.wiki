# Введение
`NetworkManager` является основным классом для настройки сетевого взаимодействия как на клиенте так и на сервере. Данный класс позволяет создавать новых клиентов, запускать сервер, отслеживать все подключения и их статистику. Для мониторинга сервера используется `NetworkStatServer`, который запускает веб-сервер с панелью мониторинга всех подключений. Подключиться к этому серверу можно через любой браузер (подробности рассмотрим ниже). Также предоставляется механизм для имитации пинга, потери пакетов и перестановки пакетов.

# Создание клиента
Для создания клиента достаточно вызвать статический метод `NetworkManager::getClient` или создать его вручную.
Пример подключения клиента к серверу. Для подключения можно использовать как единственный адрес сервера, так и пул адресов.
При использования пула адресов клиенты по порядку пытается подключиться к каждому серверу, пока попытка не будет удачной.

```cpp
auto client1 = raw::NetworkManager::getClient();

client1.connect("192.168.0.1", 3000);
raw::AddressPull pull = [
  {"192.168.0.1", 3000},
  {"192.168.0.2", 4000}
];

auto client2 = raw::NetworkManager::getClient();
client2.connect(pull);
```

Для отправки данных используются два метода `send` и `sendConfirm`. Метод `send` отправляет данные не заботясь о том дойдут, они до потребителя или нет, а `sendConfirm` ожидает пакета подтверждения на отправленные данные. На вход данные методы принимают либо `ByteArray` либо `Serializer&`.

```cpp
client.connect("192.168.0.1", 3000);

raw::TextMessage msg;
msg.setTime(1000);
msg.setText("hello");

client.sendConfirm(msg, [](raw::NetworkError err) {
  if (err.type() != raw::NetworkError::NO_ERROR) {
    std::cout << err.what() << std::endl;  
  }
}); 
```
> При подключении нескольких клиентов к одному серверу используется одно логическое подключение `NetworkConnection`. Разграничение трафика происходит за счет создания нескольких виртуальных каналов `NetworkChannel`. Все пакеты при передаче по сети маркируются номером канала. 

# Создание сервера
Для создания сервера можно использовать метод `NetworkManager::getServer`. Для запуска используется метод `run`.
Пример старта сервера.
```cpp
auto server = raw::NetworkManager::getServer();

server.run("0.0.0.0", 3000);
```

# Создание RPC на сервере
Для удаленного выполнения запросов на сервере отвечает `NetworkRouter`. `NetworkRouter` регистрирует набор `NetworkEndpoint` и маршрутизирует запросы к ним.

Пример использования
```cpp
auto server = raw::NetworkManager::getServer();

auto router = raw::NetworkManager::getRouter();
router.addEndpoint(raw::NetworkEndpoint("message", [](raw::ByteArray ba) {
  raw::TextMessage msg;
  msg.unpack(ba);
  if (msg.isValid()) {
    std::cout << "time: " << msg.getTime() << std::endl;
    std::cout << "text: " << msg.getText() << std::endl;
    // Если сообщение удалось десериализовать от клиента то возвращает клиенту тоже сообщение
    return ba;
  }

  return ByteArray();
}));
```

# Широковещательный домен
Широковещательный домен используется для синхронизации данных между клиентами сервера.
Клиент отправляет данные на сервер, после чего эти данные ретранслируются всем клиентам, подключенным к этому домену.

Пример создания домена
```cpp
auto server = raw::NetworkManager::getServer();

raw::NetworkDomain domain("local1");
server.addDomain(domain);

server.run("0.0.0.0", 3000);
```

Например мы хотим создать общий чат для обмена сообщениями или обновлять информацию о расположении юнитов на карте.

Пример подключения к широковещательному домену и отправки сообщений.

> Для отправки также доступны два метода `sendDomain` и `sendDomainConfirm` (отправка данных без и с подтверждением).

```cpp
auto client = raw::NetworkManager::getClient();

client.connect("192.168.0.1", 3000);

raw::TextMessage msg;
msg.setTime(1000);
msg.setText("hello");

client.sendDomainConfirm("local1", msg, [](raw::NetworkError err) {
  if (err.type() != raw::NetworkError::NO_ERROR) {
    std::cout << err.what() << std::endl;  
  }
}); 
```