## Функция sendRequest в тестах

Функция `pm.sendRequest` в тестах Postman используется для отправки HTTP-запросов из сценария тестирования. Она позволяет взаимодействовать с сервером и проверять работу вашего API.

Вот пример использования функции `pm.sendRequest`:

```javascript
const getEmployee = {
  url: pm.environment.get("url") + '/v1/admin/employee/get?id=' + pm.environment.get('userID'),
  method: 'GET',
  header: {
        'content-type': 'application/json',
        'authorization': 'Basic '+ pm.environment.get("key")
    }
};

pm.sendRequest(getEmployee, function (err, res) {
    if (err) {
        console.log(err);
    } else if (!Object.keys(res.json()).includes("id")) {
        throw new Error('User id is not found!');
    } else {
        console.log("Saving version and firstName in Pre-request Script");
        pm.environment.set("docVersion", res.json().version);
        pm.environment.set("oldFirstName", res.json().firstName);
    }
});
```

В этом примере мы используем функцию `pm.sendRequest` для отправки GET-запроса на определенный URL. URL формируется из значения переменной окружения `url` и параметра `id`, полученного из переменной окружения `userID`.

Мы также указываем заголовки запроса, включая тип контента и авторизацию с использованием значения переменной окружения `key`.

После отправки запроса функция `pm.sendRequest` обрабатывает ответ от сервера через обратный вызов. Обратный вызов является функцией, которая выполняется после получения ответа.

В нашем примере обратный вызов принимает два параметра: `err` (ошибка) и `res` (ответ). В обработчике обратного вызова мы выполняем следующие действия:

- Если произошла ошибка при отправке запроса, выводим ее в консоль.
- Если в ответе от сервера отсутствует ключ "id" в объекте JSON, выбрасываем ошибку "User id is not found!".
- Если все проверки прошли успешно, сохраняем значения `version` и `firstName` из ответа в переменные окружения `docVersion` и `oldFirstName` соответственно.

Этот пример демонстрирует использование функции `pm.sendRequest` вместе с переменными окружения для выполнения GET-запроса, обработки ответа и сохранения данных в переменных окружения для дальнейшего использования в других запросах или скриптах.

