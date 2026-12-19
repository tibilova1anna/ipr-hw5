# Отчет по ДЗ 5

Тибилова Анна, БПМИ268

Я нарешала на **8 баллов**.

## 4. Готовый инструмент на localhost

Работала на Windows в PowerShell 5.1, Python 3.14.7. Установила зависимости из `requirements.txt` и запустила сервер в первом терминале:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe server.py --host 127.0.0.1 --port 8000
```

Сервер запустился: `Uvicorn running on http://127.0.0.1:8000`. Запросы отправляла из второго терминала. Ниже приведены выполненные команды и полученные ответы (без лишних HTTP-заголовков).

### `initialize`: моя команда и ответ

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-11-25\",\"capabilities\":{},\"clientInfo\":{\"name\":\"tibi-client\",\"version\":\"1.0\"}}}"
```

Ответ:

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер согласовал версию протокола `2025-11-25`.

### `notifications/initialized`: моя команда и HTTP-статус

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"method\":\"notifications/initialized\"}"
```

Ответ:

```text
HTTP/1.1 202 Accepted
content-type: application/json
content-length: 0
```

Тело ответа пустое: это уведомление без `id`.

### `tools/list`: моя команда и ответ

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\"}"
```

Ответ:

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### `tools/call`: моя команда и ответ

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"tools/call\",\"params\":{\"name\":\"ping\",\"arguments\":{}}}"
```

Ответ:

```text
HTTP/1.1 200 OK
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

### На что я посмотрела в `inputSchema`, чтобы выбрать аргументы

В схеме инструмента `ping` указаны тип `object` и пустое поле `properties`. Значит, инструмент не принимает параметров. Поэтому в `tools/call` передала имя `ping` и пустой объект `arguments: {}`. Сервер вернул `pong`, а `isError: false` показывает, что ошибок при вызове не было.

## 6. Поиск аудитории на localhost

В файле [starter/tools.py](starter/tools.py) реализовала функцию `lookup_club_room`. Она перебирает записи в `SCHEDULE`, сравнивает `club_id` с переданным значением и возвращает `room`. Если клуб не найден, возвращает строку «Клуб не найден». Сравнение учитывает регистр. В [starter/server.py](starter/server.py) импортировала функцию и зарегистрировала её с помощью `mcp.tool()(lookup_club_room)`.

### Вывод тестов

Команда:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Результат:

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.004s

OK
```

### Список инструментов после регистрации поиска

Перезапустила сервер, повторила инициализацию и отправила запрос:

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\"}"
```

Ответ (JSON отформатирован для читаемости):

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {"properties": {}, "type": "object", "title": "pingArguments"},
        "name": "ping",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "",
        "inputSchema": {
          "properties": {"club_id": {"title": "Club Id", "type": "string"}},
          "required": ["club_id"],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {"result": {"title": "Result", "type": "string"}},
          "required": ["result"],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

HTTP-статус: `200 OK`. В списке есть оба инструмента: `ping` и `lookup_club_room`. В схеме поиска указано, что обязательный аргумент `club_id` имеет тип `string`.

### Мои вызовы для `orbit` и `ORBIT` и оба результата

**Вызов для `orbit`:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":4,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"orbit\"}}}"
```

Ответ:

```text
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

**Вызов для `ORBIT`:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":5,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"ORBIT\"}}}"
```

Ответ:

```text
HTTP/1.1 200 OK

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

В обоих случаях `isError: false`. Поиск работает с учетом регистра, а отсутствие клуба обрабатывается обычным ответом, без ошибки инструмента.


## 8. Контейнер на ВМ

Для этого уровня использовала свой ноутбук с Docker Desktop (Linux-контейнеры), как разрешено в шкале оценивания. Отдельную облачную ВМ не создавала. Версия Docker: 29.9.3.

После проверки на localhost остановила обычный Python-сервер через Ctrl+C. Скопировала `Dockerfile.example` в `Dockerfile` и заполнила его.

### Dockerfile

Файл: [starter/Dockerfile](starter/Dockerfile).

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

Внутри контейнера сервер слушает `0.0.0.0:8000`, а опубликованный порт доступен только на `127.0.0.1:8000` ноутбука.

### Мои команды сборки и запуска

Из папки `starter`:

```powershell
Copy-Item Dockerfile.example Dockerfile
notepad Dockerfile
docker build -t tibi-mcp .
docker run -d --name tibi-mcp-server -p 127.0.0.1:8000:8000 tibi-mcp
```

Сборка прошла успешно. Фрагменты вывода:

```text
[+] Building 73.0s (10/10) FINISHED
...
=> naming to docker.io/library/tibi-mcp:latest
=> unpacking to docker.io/library/tibi-mcp:latest
```

### Вывод одного сеанса: docker ps, список инструментов и вызов поиска

В том же терминале после запуска контейнера выполнила:

```powershell
docker ps
```

Результат:

```text
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                    NAMES
78e3541587bb   tibi-mcp   "python server.py --…"   14 seconds ago   Up 13 seconds   127.0.0.1:8000->8000/tcp tibi-mcp-server
```

Статус `Up` показывает, что контейнер работает. Затем в том же сеансе отправила MCP-запросы к серверу в контейнере. Ниже — команды и ответы (время в заголовках HTTP указано в GMT).

**Инициализация:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-11-25\",\"capabilities\":{},\"clientInfo\":{\"name\":\"tibi-client\",\"version\":\"1.0\"}}}"
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 22:14:30 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

**Уведомление о готовности:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"method\":\"notifications/initialized\"}"
```

Ответ:

```text
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 22:14:40 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

**Список инструментов:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\"}"
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 22:14:47 GMT
server: uvicorn
content-type: application/json
content-length: 678

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

**Вызов поиска для `orbit`:**

```powershell
curl.exe --% -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":4,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"orbit\"}}}"
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 22:14:56 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

В контейнере сервер вернул оба инструмента: `ping` и `lookup_club_room`. Вызов поиска с аргументом `club_id: "orbit"` вернул аудиторию `Б-204` и `isError: false`. Таким образом, тот же MCP-сервер работает и в Docker.
