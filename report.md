# Отчет по ДЗ 5

Я нарешал на **4**

## 4. Готовый инструмент на localhost

- `initialize`: 
Команда:
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "my-client",
        "version": "1.0"
      }
    }
  }'
Ответ: HTTP/1.1 200 OK
- `notifications/initialized`:
Команда:
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
Ответ: HTTP/1.1 202 Accepted
- `tools/list`: 
Команда:
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }'
Ответ: HTTP/1.1 200 OK
- `tools/call`: 
Команда:
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
Ответ: HTTP/1.1 200 OK
{
  "result": "pong"
}
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
У инструмента ping поле properties пустое, поэтому передал пустой объект arguments: {}

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
